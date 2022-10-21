
## Notes

You don't need to install the `pass` tool itself in the AppVM, since it is already installed in the vault.

For the following instructions you need:
- An AppVM with network access, from which to download `risq` and its dependencies.
- A client AppVM (or a DisposableVM Template), in which to install client tools
- Another FedoraVM in which to package the RPM to be installed in dom0.
- A working vault VM installation, and its TemplateVM.
- Access to dom0 user policies, in `/etc/qubes/policy/`.


## Qubes-pass

### ClientVM
You can find the corresponding installation instructions on [the qubes-pass repository](https://github.com/Rudd-O/qubes-pass#installing-the-software).
While those instructions should evolve over time, you might want to check that they still
match with those below.

First clone the repository in your networked AppVM, and copy it into you client AppVM:
```
git clone https://github.com/Rudd-O/qubes-pass.git
qvm-copy qubes-pass
```
In the client AppVM, go into the repository, and install the client program. Note that while
the Makefile is made to work with Fedora VMs, it seems that it also works as is in Debian ones.
```
cd ~/QubesIncoming/<networked_appvm>/qubes-pass
BINDIR=/usr/local sudo make install-client
```

Finally, to create a reference to our vault VM, use the following command:
```
cat <name_of_vaultVM> | sudo tee /rw/config/pass-split-domain
```
#### Optional
The last command above suggests you to link the installed program to a `/usr/libexec` path,
in order to trick other programs into thinking they actually use `pass`. While this might
be useful/needed in some cases (like for browser plugins), it is not needed by `risq`.
If you want to perform this, however, you need to declare that link your clientVM' TemplateVM:
```
sudo ln -sf $/usr/local/bin/qvm-pass /usr/libexec/qubes-pass/pass
```
### VaultVM
Now we install the relevant policies in the vault VM **TemplateVM**.
First `qvm-copy` the git repository in the vault TemplateVM, then:
```
cd ~/QubesIncoming/<networked_appvm>/qubes-pass
sudo make install-service
cd ~ && rm -rf QubesIncoming/<networked_appvm>
sudo poweroff
```
Restart the vault AppVM to make the changes effective.

### Dom0
We finally install the relevant policies in dom0. For this, we package an RPM and copy it into
dom0, then install it.

We first `qvm-copy` the `qubes-pass` repository into a **Fedora VM**: 
```
qvm-copy-to-vm <fedora_vm> qubes-pass
```
In the Fedora VM, we then package the dom0 RPM:
```
cd ~/QubesIncoming/<networked_appvm>/qubes-pass
make rpm
```

Open a dom0 terminal, copy the rpm file, install it and remove the package file
(replace **both** VM placeholders and the `version` in the first command) with the following:
```
qvm-run --pass-io <fedora_vm> 'cat ~/QubesIncoming/<networked_appvm>/qubes-pass/qubes-pass-dom0-<version>.noarch.rpm' > qubes-pass-dom0-<version>.noarch.rpm
sudo dnf install qubes-pass-dom0-<version>.noarch.rpm
rm qubes-pass-dom0-<version>.noarch.rpm
```

The default policy is `Ask`, which I would personally advise to let as is, in order to further
prevent any intruder in the client AppVM to be able to query one or all passwords in the vault.


## Risq

We can now install the `risq` and its completions in our client AppVM, or in its DisposableVM template.
The following commands download the CLI, its completions, the signature and the sha256sum, and verify 
that the sha256 and GPG signature are valid/correct. In our networked AppVM:
```
wget https://github.com/wizardofhoms/risq/releases/download/0.1.0/risq
wget https://github.com/wizardofhoms/risq/releases/download/0.1.0/risq.gpg
wget https://github.com/wizardofhoms/risq/releases/download/0.1.0/risq.sha
wget https://github.com/wizardofhoms/risq/releases/download/0.1.0/_risq

# Import wizardofhoms GPG key
gpg --keyserver keys.openpgp.org --search wizardofhoms@proton.me
gpg --verify risq.gpg
sha256sum -c risq.sha
```
Alternatively, you can get the GPG keys here: https://keys.openpgp.org/search?q=wizardofhoms@proton.me

Once done, move the files over to your client AppVM, or in its DisposableVM template:
```
qvm-copy risq _risq
```

In the client AppVM, install the CLI and the completions:
```
# Command CLI 
sudo mv ~/QubesIncoming/<networked_appvm>/risq /usr/local/bin/risq  && sudo chmod +x /usr/local/bin/risq
# Completions
sudo mkdir -p /usr/local/share/zsh/site-functions
sudo cp QubesIncoming/<networked_appvm>/_risq /usr/local/share/zsh/site-functions/_risq
```

Your client AppVM is now ready to interact with the vault. To test it, open an identity and use:
```
risq pass
```

This should print the list of passwords saved in the password-store.
