# Initial steps
- Clone repository from: `git clone --bare https://github.com/GoogleCloudPlatform/agent-starter-pack.git`
- Create private repository in github: `git@github.com:jth1911/private-agent-starter.git`
- Push mirroded content: `git push --mirror git@github.com:jth1911/private-agent-starter.git`
- Remove the temporary directory
- Clone new private repo: `git clone git@github.com:jth1911/private-agent-starter.git`

# Get Started

# Create and activate a Python virtual environment
python3 -m venv .venv && source .venv/bin/activate



gcloud config set account 'jamesharding@google.com'
gcloud config set project 'sungyong-internship'
gcloud auth login
