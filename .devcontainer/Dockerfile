# Base image
FROM mcr.microsoft.com/devcontainers/base:alpine

# Install dependencies
RUN apk update && apk add --no-cache \
    python3 py3-pip ansible git bash curl unzip openssh \
    azure-cli \
    aws-cli \
    git-lfs \
    terraform

# Initialize git-lfs
RUN git lfs install

# Set up Ansible directory
WORKDIR /workspace

# Install useful Python modules
RUN pip install boto3 botocore azure-identity

# Default shell
CMD [ "bash" ]
