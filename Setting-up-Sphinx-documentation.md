# Setting up Sphinx documentation
[Sphinx](https://www.sphinx-doc.org/en/master/index.html) is a professional-style automatic documentation generator based on Doxygen comments in the code. It is also possible to create custom documentation using the ReStructuredText (**rst** for short).

This wiki page will utilize information from the official [Sphinx documentation](https://www.sphinx-doc.org/en/master/index.html) as well as my (Viko's) personal experiences with using Sphinx.

## [Installing Sphinx](https://www.sphinx-doc.org/en/master/usage/installation.html)

Depending on the operating system in use, the installation process might look slightly different. This documentation will only talk about Linux and Windows. First step, either way, is to create a virtual environment. For Windows, we will use Python's PyPi, while for Linux we use Nix. Hypothetically we could also use Conda, but we probably won't.

Sphinx will be put as a package in the package handler, so when we run the virtual environment, Sphinx should automatically be installed. After installation, we can double check that Sphinx is available by running
```bash
sphinx-build --version
```

### Linux

1. Install Nix.
```bash
sh <(curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install) --daemon
```
2. Enable experimental features. In `~/.config/nix/nix.conf` or `/etc/nix/nix.conf`, add the following:
```
experimental-features = nix-command flakes
```
3. Create a flake.nix file. In the project root, run
```bash
nix flake init
```
4. Configure the flake file. Add the following under `outputs\devShells.default\packages`:
```
doxygen
python3
python3Packages.sphinx
python3Packages.furo
python3Packages.breathe
```

<details>
<summary><strong>View example file: Flake.nix</strong></summary>
<pre>
<code>
{
  description = "C/C++ development environment with CMake";
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };
  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in
      {
        devShells.default = pkgs.mkShell {
          name = "Chronica Regna Factorum";
          packages = with pkgs; [
            # Build system
            gdb
            cmake
            pkg-config
            # Documentation
            doxygen
            python3
            python3Packages.sphinx
            python3Packages.furo
            python3Packages.breathe
          ];
          shellHook = ''
            echo "C/C++ dev environment ready"
          '';
        };
      });
}

</code>
</pre>
</details>

5. Run the environment
```bash
nix develop
```

### Windows

////

## Setting up Sphinx

After Sphinx is installed, we can run the following command. This will create a Sphinx source directory with a `conf.py` file with the most basic necessities, which can be configured later. This can be run in the project's root directory:
```bash
sphinx-quickstart
```