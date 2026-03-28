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
<summary><strong>View example file: flake.nix</strong></summary>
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

5. Run the environment. This will have to be done every time you want to use the packages in flake.nix
```bash
nix develop
```

### Windows

////

## Setting up Sphinx

After Sphinx is installed, we can run the following command. This will create a Sphinx source directory with a `conf.py` file with the most basic necessities, which can be configured later. This can be run in the directory `$root/Code/docs`. If prompted about whether you want to separate the `source` and `build` directory, enter `y` for yes:
```bash
sphinx-quickstart
```

In the project root, we can also run the following command. It will create what's called a Doxyfile, with all the configurations for setting up Sphinx. We can change the configurations later.
```bash
doxygen -g
```

## Configuring the Doxyfile

The Doxyfile is large, so use the search tool to find the needed configurations. We will configure the Doxyfile relative to `$root/Code/docs`.
```py
OUTPUT_DIRECTORY  = doxygen
INPUT             = ../src
GENERATE_HTML     = NO
GENERATE_LATEX    = NO
GENERATE_XML      = YES

# NOTE! RECURSIVE is only necessary if you have subdirectories with code. If src/ has a lot of files, e.g. external libraries, these will all be added if RECURSIVE = YES
RECURSIVE         = YES
```

### Additional configurations:
```py
EXTRACT_ALL       = YES
EXTRACT_PRIVATE   = YES
EXTRACT_STATIC    = YES
EXCLUDE           =     # any files or directories to exclude from documentation
EXCLUDE_PATTERNS  =     # any file patterns to exclude from documentation
```

## Configuring the `conf.py`

The `conf.py`, found in `docs/source`, should look something like this:
```py
import os, sys

# Project configurations – may be changed as wished

project = 'Chronica Regna Factorum'
copyright = '2026, CRF Team'
author = 'CRF Dev Team'
release = '1'

# General configurations – should not be tweaked unless you know what you're doing

sys.path.insert(0, os.path.abspath('..'))

extensions = ['breathe']

template_path = ['templates']
exclude_patterns = []

breathe_projects = {
    "Chronica Regna Factorum": "../doxygen/xml"
}
breathe_default_project = "Chronica Regna Factorum"

# Configurations for HTML output

html_theme = "furo"
html_static_path = ['static']
```

Any configurations later found to be wanted may be added.

## Updating the index file

Find the index file, at `docs/source/index.rst`. The file uses ReStucturedText format.

Configure the `toctree directive` as the following:
```rst
.. toctree::
   :maxdepth: 2

   api/filelist
```

## Configuring the Makefile and `make.bat`

### Makefile

In the `docs/Makefile`, add the following at the end of the file:
```Makefile
# Build docs: Doxygen + breathe + sphinx
docs: 
	doxygen ../Doxyfile
	@if [ -d source/api ]; then rm -rf source/api; fi
	breathe-apidoc -o source/api doxygen/xml
	sed -i 's|file/\*|file/*_8h|g' source/api/filelist.rst
	make html
```

If you're now located in the `docs/` directory, you can run the command
```bash
make docs
```
The Makefile will then automatically go through every step of generating the XML files and from that creating the HTML pages

### `make.bat`

////

## Updating .gitignore

The following directories should be ignored:
```
Code/docs/build
Code/docs/doxygen
Code/docs/source/api
```

| What you are documenting | Tags you use |
| --- | --- |
| **Function / method** | ``@brief``, ``@param``, ``@return``, ``@throws`` |
| **Class / struct** | ``@brief``, ``@details`` |
| **Enum** | ``@brief`` (and ``///<`` for each value) |
| **Variable / constant** | ``@brief`` |
| **File** | ``@file``, ``@brief``, ``@author``, etc. |