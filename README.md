# codebots

# solBrain

## 0) Instructions

0. Install agent:
```shell
curl -fsSL https://opencode.ai/install | bash
opencode
/connect
/init
```

### check usage

info here: https://github.com/ryoppippi/ccusage
```shell
# Recommended install - always include @latest to ensure you get the newest version
npx ccusage@latest

# Basic usage
npx ccusage          # Show daily report (default)
npx ccusage daily    # Daily token usage and costs
npx ccusage monthly  # Monthly aggregated report
npx ccusage session  # Usage by conversation session
npx ccusage blocks   # 5-hour billing windows
npx ccusage statusline  # Compact status line for hooks (Beta)

# Filters and options
npx ccusage daily --since 20250525 --until 20250530
npx ccusage daily --json  # JSON output
npx ccusage daily --breakdown  # Per-model cost breakdown
npx ccusage daily --timezone UTC  # Use UTC timezone
npx ccusage daily --locale ja-JP  # Use Japanese locale for date/time formatting

# Project analysis
npx ccusage daily --instances  # Group by project/instance
npx ccusage daily --project myproject  # Filter to specific project
npx ccusage daily --instances --project myproject --json  # Combined usage

# Compact mode for screenshots/sharing
npx ccusage --compact  # Force compact table mode
npx ccusage monthly --compact  # Compact monthly report
```


### Instal Solana CLI
```shell
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
echo 'PATH="/home/codespace/.local/share/solana/install/active_release/bin:$PATH"' >> ~/.zshrc
```

restart terminal:
```shell
source ~/.bashrc # If using Bash
source ~/.zshrc # If using Zsh
```


### Install skills

Installing Solana.New core skills from https://github.com/sendaifun/solana-new:
```shell
curl -fsSL https://www.solana.new/setup.sh | bash
```

Installing additional Solana skills for Defi Operations:
```shell
npx skills add sendaifun/skills
```

### 🚀  Surfpool

If you don't have Surfpool installed yet, install it via:
```bash
curl -sL https://run.surfpool.run/ | bash
export PATH="$HOME/.local/bin:$PATH"
```

Open a separate terminal window and start Surfpool to fork Solana Mainnet-Beta locally. This gives us access to the real Kamino programs while allowing us to freely manipulate the state.

```bash
surfpool start -u https://api.mainnet-beta.solana.com
```
*(Leave this terminal running in the background. Your local RPC will be available at `http://127.0.0.1:8899`)*

Kill processes manually:
```bash
ps aux | grep surfpool
kill -9 PID
```

## 1) Vertex ai

### Launch the Proxy:
Point to your JSON key and start coder:
exec -l $SHELL
```shell
    export VERTEX_PROJECT="verbatum-ai"
    export VERTEX_LOCATION="global"
```

```shell
    curl https://sdk.cloud.google.com | bash
    xec -l $SHELL
```

```shell
    gcloud auth application-default login
```

```shell
    export GOOGLE_APPLICATION_CREDENTIALS="gcp-key.json"
```
