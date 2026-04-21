# rustlet-rt

## Setup Dev Environment

### Clone the required repositories

```bash
# Create a working directory for all your Rustlet-RT applications and the OSAL (e.g. rustlet-rt/)
mkdir rustlet-rt
cd rustlet-rt

# Clone the gitlab-profile repository
git clone git@git.aerospace-lab.de:rustlet-rt/gitlab-profile.git
# Clone the OSAL repository
git clone git@git.aerospace-lab.de:rustlet-rt/osal.git

# Create a sub-directory for your Rustlet-RT applications (e.g. rustlet-rt/applications)
mkdir applications
cd applications

# Clone the example Rustlet-RT application "poc"
git clone git@git.aerospace-lab.de:rustlet-rt/applications/poc.git

# Navigate back to the root of your working directory
cd ..

# Create a sub-directory for your Rustlets (e.g. rustlet-rt/rustlets)
mkdir rustlets
cd rustlets

# Clone the example Rustlet "rustlet_test"
git clone git@git.aerospace-lab.de:rustlet-rt/rustlets/rustlet_test.git

# Pull all submodules (e.g. "cmake", "zephyr-al", ...) for all repositories
# Navigate to each repository and run the following command:
git pull --recurse-submodules
git submodule update --init --recursive

```

### Activate the Environment

Copy the file `activate_template` and rename to `activate`.
Edit `activate` so it contains all your paths and env variables.

```bash
# Activate the env
source activate

```

### Run `osal` build

Build the OSAL:

1. `cd <PATH_TO_REPO>/rustlet-rt/osal`
2. Run `./build.sh -v xtensa`.
3. Run `./build.sh -v xtensa --release`

### Run `rustlet_test` build

Build your rustlet:

1. `cd <PATH_TO_REPO>/rustlet-rt/rustlets/rustlet_test`
2. Run `./build.sh -v xtensa`.
3. Run `./build.sh -v xtensa --release`


### Build complete Application

1. `cd <PATH_TO_REPO>/applications/poc`
2. Build with `./build.sh [OPTIONS] <BOARD> [WEST_OPTIONS]` (e.g. `./build.sh -v olimex_esp32_poe_iso/esp32/procpu`)

## Update

Enter the repo you want to update (e.g. `osal`) and follow these steps:

1. Run `git pull`
2. Run `git pull --recurse-submodules`
3. Run `git submodule update --init --recursive` 