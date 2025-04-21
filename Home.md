Welcome to the MLOps wiki!


## How to launch `MlFlow`
* `mlflow ui --backend-store-uri sqlite:///mlflow.db`

#### Backend Store
- Is basically where all metadata are saved(local file system can be used or a database)

#### Artifacts Store
- either a remote storage for this or make use of the local file system

#### Tracking server
- locally
- remote host