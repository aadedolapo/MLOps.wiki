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

### How to launch the `MlFlow` server using AWS and PostgreSQL

* `mlflow server -h 0.0.0.0 -p 5000 --backend-store-uri postgresql://database_user:database_password@database-EndPoint:5432/mlflow_db --default-artifact-root s3://bucket_name`

OR

* `mlflow server -h 0.0.0.0 -p 5000 --workers 2 --backend-store-uri postgresql://db-user:db-password@db-endpoint:5432/mlflow_db --default-artifact-root s3://bucket-name --gunicorn-opts "--timeout 120"`