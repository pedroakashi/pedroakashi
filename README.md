import os

os.environ.setdefault("AWS_DEFAULT_REGION", "sa-east-1")
os.environ.setdefault("HUBBLE_ROLE_ARN", "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role")
os.environ.setdefault("SFG_BUCKET_RECEIVE", "b2b-receive-dev")
os.environ.setdefault("SFG_PREFIX", "mx3")
os.environ.setdefault("BUCKET_ENTRADA", "mx3-sftp-entrada-dev")
os.environ.setdefault("TRANSFORMADORA_FUNCTION", "mx3-transformadora-dev")
