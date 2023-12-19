**Objectives in this Project!**

1. Create an Amazon S3 bucket
2. Create an S3 Access Point
3. Create an AWS Lambda function to modify images
4. Create an S3 Object Lambda Access Point


**Create an S3 Bucket**
- Click on create bucket
- Bucket name enter a globally unique bucket name
- click create

**Upload a file and object**
-Go to the Objects tab and choose upload
- Click on add files and upload a file and object

**Create an S3 Access Point**
-  Will be used to support the S3 Object Lambda Access Point
- In the S3 tab on the left click on Access Point. 
- In properties enter an **access point name**
- Click on Browse S3 button. Next set the network origin as **Internet**
- Click Create access point

**Create the Lambda Function using CloudShell Terminal**
-Copy and paste this code

```bash
# Install the required libraries to build new python
sudo yum install gcc openssl-devel bzip2-devel libffi-devel -y
# Install Pyenv
curl https://pyenv.run | bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
source ~/.bash_profile

# Install Python version 3.9
pyenv install 3.9.13
pyenv global 3.9.13

# Build the pillow Lambda layer
mkdir python
cd python
pip install pillow -t .
cd ..
zip -r9 pillow.zip python/
aws lambda publish-layer-version \
    --layer-name Pillow \
    --description "Python Image Library" \
    --license-info "HPND" \
    --zip-file fileb://pillow.zip \
    --compatible-runtimes python3.9
```