# rustlet-rt

## Setup Dev Environment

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

1. Activate west env with `source ~/zephyrproject/.venv/bin/activate`
2. Build with `west build -b olimex_esp32_poe_iso/esp32/procpu <PATH_TO_REPO>/rustlet-rt/applications/poc --pristine -p always`

## Update

Enter the repo you want to update (e.g. `osal`) and follow these steps:

1. Run `git pull`
2. Run `git pull --recurse-submodules`
3. Run `git submodule update --init --recursive` 