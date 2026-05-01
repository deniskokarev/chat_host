# Chat Host Ansible Playbook

Ansible playbook to configure a suite of chat tools on a local or remote box:
- **llamacpp** - High-performance LLM inference server
- **models** - Download HuggingFace models for use with llamacpp
- **openwebui** - Web UI for interacting with LLM backends
- **whisper** - Speech-to-text transcription (planned)

## Prerequisites

- Ansible 2.14+
- Python 3.9+
- Target machine with Ubuntu 22.04+ or similar Debian-based distro
- Sudo access on target machine
- Sufficient disk space for models (50GB+ recommended)
- NVIDIA GPU with CUDA support (optional but recommended)

## Quick Start

1. Clone this repository
2. Review and customize the inventory file
3. Run the playbook:

```bash
cd ansible
ansible-playbook -i inventory site.yml --ask-become-pass
```

## Inventory

The default inventory (`ansible/inventory`) targets localhost with sudo access:

```ini
[chat_servers]
localhost ansible_connection=local ansible_become=true
```

For remote hosts, create your own inventory file:

```ini
[chat_servers]
myserver.example.com ansible_user=ubuntu ansible_become=true
```

## Roles

### llamacpp

Builds, installs, and launches llama.cpp server.

**Variables:**
- `llamacpp_version`: Git branch/tag to build (default: `master`)
- `llamacpp_repo`: Repository URL (default: `https://github.com/ggerganov/llama.cpp`)
- `llamacpp_install_dir`: Installation directory (default: `/opt/llamacpp`)
- `llamacpp_build_cuda`: Enable CUDA support (default: `true`)
- `llamacpp_server_host`: Server bind address (default: `0.0.0.0`)
- `llamacpp_server_port`: Server port (default: `8080`)
- `llamacpp_model_path`: Path to GGUF model file
- `llamacpp_extra_args`: Additional server arguments

### models

Downloads HuggingFace models in GGUF format for use with llamacpp.

**Variables:**
- `models_dir`: Directory to store models (default: `/opt/models`)
- `models_list`: List of models to download

Example models configuration:

```yaml
models_list:
  - name: "llama-3.2-3b-instruct"
    repo: "bartowski/Llama-3.2-3B-Instruct-GGUF"
    file: "Llama-3.2-3B-Instruct-Q4_K_M.gguf"
  - name: "mistral-7b-instruct"
    repo: "TheBloke/Mistral-7B-Instruct-v0.2-GGUF"
    file: "mistral-7b-instruct-v0.2.Q4_K_M.gguf"
```

### openwebui

Builds, installs, and launches Open WebUI.

**Variables:**
- `openwebui_version`: Git branch/tag (default: `main`)
- `openwebui_repo`: Repository URL (default: `https://github.com/open-webui/open-webui`)
- `openwebui_install_dir`: Installation directory (default: `/opt/openwebui`)
- `openwebui_host`: Server bind address (default: `0.0.0.0`)
- `openwebui_port`: Server port (default: `3000`)
- `openwebui_data_dir`: Data directory (default: `/opt/openwebui/data`)
- `openwebui_ollama_api_base_url`: Backend API URL (default: `http://localhost:8080`)

## Usage Examples

### Deploy to localhost

```bash
cd ansible
ansible-playbook -i inventory site.yml --ask-become-pass
```

### Deploy to remote server

```bash
cd ansible
ansible-playbook -i myinventory site.yml -u ubuntu --ask-become-pass
```

### Run specific roles

```bash
# Only build llamacpp
ansible-playbook -i inventory site.yml --tags llamacpp --ask-become-pass

# Only download models
ansible-playbook -i inventory site.yml --tags models --ask-become-pass

# Only setup openwebui
ansible-playbook -i inventory site.yml --tags openwebui --ask-become-pass
```

### Custom variables

```bash
ansible-playbook -i inventory site.yml \
  -e "llamacpp_server_port=8081" \
  -e "openwebui_port=3001" \
  --ask-become-pass
```

## Services

After deployment, the following systemd services will be running:

- `llamacpp` - LLM inference server on port 8080
- `openwebui` - Web UI on port 3000

Access the web UI at: http://localhost:3000

## Configuration

### Adding Models

Edit `ansible/roles/models/defaults/main.yml` to add models to download:

```yaml
models_list:
  - name: "my-model"
    repo: "username/repo-name"
    file: "model-file.gguf"
```

Or pass via command line:

```bash
ansible-playbook -i inventory site.yml -e '{
  "models_list": [
    {
      "name": "llama-3.2-3b",
      "repo": "bartowski/Llama-3.2-3B-Instruct-GGUF",
      "file": "Llama-3.2-3B-Instruct-Q4_K_M.gguf"
    }
  ]
}' --ask-become-pass
```

### GPU Support

llamacpp role automatically detects and configures CUDA if available. To disable:

```bash
ansible-playbook -i inventory site.yml -e "llamacpp_build_cuda=false" --ask-become-pass
```

## Directory Structure

```
.
├── README.md
└── ansible/
    ├── inventory
    ├── site.yml
    └── roles/
        ├── llamacpp/
        │   ├── tasks/
        │   ├── templates/
        │   ├── defaults/
        │   └── handlers/
        ├── models/
        │   ├── tasks/
        │   └── defaults/
        └── openwebui/
            ├── tasks/
            ├── templates/
            ├── defaults/
            └── handlers/
```

## Troubleshooting

### Build failures

Ensure build dependencies are installed:
```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git python3 python3-pip
```

### CUDA issues

Check NVIDIA driver and CUDA toolkit:
```bash
nvidia-smi
nvcc --version
```

### Service status

```bash
sudo systemctl status llamacpp
sudo systemctl status openwebui
sudo journalctl -u llamacpp -f
sudo journalctl -u openwebui -f
```

### Port conflicts

If ports 8080 or 3000 are in use, override them:

```bash
ansible-playbook -i inventory site.yml \
  -e "llamacpp_server_port=8081 openwebui_port=3001" \
  --ask-become-pass
```

## Security Notes

- Services bind to all interfaces by default (0.0.0.0). For production, consider binding to localhost and using a reverse proxy.
- No authentication is configured by default on llamacpp server. Use firewall rules or reverse proxy for access control.
- Open WebUI should be placed behind HTTPS in production.

## License

MIT
