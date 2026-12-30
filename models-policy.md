# Policy for setup default models list:
Help to provide GPU and CPU configuration for models to use:
1. provide two different groups: one for GPU and one for CPU for users to choose as configuration in the WebUI config page as default for comparison forecasts (stocks) using guide below. And, user can create Customized Group of user's own pick and choose for the run environment in the Web UI Configuration 
# Policy for setup default models list:

Using command "nvidia-smi" to detect the existence of GPU:

## If GPU existing, then use the following models for defaults and comparing all:
    - Chronos-3 Small
    - Chronos-3 Base
    - Kronos-base
    - TimesFM 3.0

## If No GPU existing, then use the following models for defaults and comparing all:
    - Chronos-3 Small
    - Chronos-3 Base
    - Kronos-mini
    - Kronos-small
    - Kronos-base
    - TimesFM 3.0

## User can use either the config file or the web UI to change different models selection and save the changes to persisted model default config file (e.g., models/models-config.yaml)

