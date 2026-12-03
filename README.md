# Code snippets
```python
def configure_matplotlib() -> None:
    """Set the Agg backend, IBM Plex Mono, and major+minor ticks/grid as the global matplotlib style."""
    import matplotlib
    import matplotlib.font_manager as fm

    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    if FONT_FAMILY not in {f.name for f in fm.fontManager.ttflist}:
        raise RuntimeError(
            f"Required font '{FONT_FAMILY}' is not installed. "
            "Install it system-wide (e.g. `sudo apt install fonts-ibm-plex`), then re-run."
        )

    plt.rcParams["font.family"] = FONT_FAMILY
    plt.rcParams["xtick.minor.visible"] = True
    plt.rcParams["ytick.minor.visible"] = True
    plt.rcParams["axes.grid"] = True
    plt.rcParams["axes.grid.which"] = "both"
    plt.rcParams["axes.axisbelow"] = True


def style_axes_grid(ax) -> None:
    """Major grid solid; minor grid dashed and lighter. Both drawn under patches."""
    ax.set_axisbelow(True)
    ax.grid(True, which="major", linestyle="-", alpha=0.5)
    ax.grid(True, which="minor", linestyle="--", alpha=0.25)
    ax.tick_params(axis="both", which="minor", colors=(0.0, 0.0, 0.0, 0.35))
```

# Assorted Scripts and Configs

## Ubuntu 20 Specific Setup

``` bash
sudo apt update && sudo apt -y upgrade
sudo apt install -y git gnome-tweaks vim xclip curl tree flameshot cmake xorg-dev libglu1-mesa-dev git-lfs ffmpeg kazam gpustat meshlab liburdfdom-tools terminator python3.8-venv python3-wheel python3-pip python3.8-dev caffeine openssh-server tmux

python3.8 -m pip install --upgrade pip
git config --global user.email "jsmorgan6@gmail.com"

# Install python3.10
# download source from https://www.python.org/downloads/release/python-3100/
cd ~/Downloads/Python-3.10.0
./configure --enable-optimizations
make -j 5
sudo make altinstall
python3.10


# snap installs need to be entered one by one for some reason
sudo snap install chromium
sudo snap install slack
sudo snap install okular
sudo snap install code --classic
sudo snap install sublime-text --classic
sudo snap install gnome-terminator --beta
sudo snap install standard-notes
sudo snap connect standard-notes:password-manager-service


# System settings
Tweaks -> Keyboard and Mouse -> Additional Layout Options -> Ctrl position -> Caps Lock as Ctrl
Settings -> Power -> Screen Blank -> 15 minutes
Settings -> Accessibility -> Repeat Keys -> Delay/Speed more aggressive 
Terminator -> Prefereces -> Profiles -> Scrolling, check 'Infinite Scrollback'

# CUDA INSTALL
...
# check
nvcc --version
```

## Ubuntu 22 Specific Setup
```bash
# apts
sudo apt update && sudo apt upgrade
sudo apt install -y gnome-shell-extension-manager gnome-tweaks git vim xclip curl tree cmake xorg-dev libglu1-mesa-dev git-lfs ffmpeg kazam gpustat meshlab liburdfdom-tools terminator python3-wheel openssh-server tmux

# snaps
sudo snap install standard-notes slack

# System settings
Tweaks -> Keyboard and Mouse -> Additional Layout Options -> Ctrl position -> Caps Lock as Ctrl
Settings -> Power -> Screen Blank -> 15 minutes
Settings -> Accessibility -> Repeat Keys -> Delay/Speed more aggressive 
Settings -> Multitasking -> Hot Corner = true
Settings -> Multitasking -> Application Switching -> "Include applications from the current workspace only"
```


## Ubuntu 24 Specific Setup
```bash
# apts
sudo apt update && sudo apt upgrade
sudo apt install -y gnome-shell-extension-manager gnome-tweaks git gnome-tweaks vim xclip curl tree cmake openssh-server tmux

# snaps
sudo snap install standard-notes
sudo snap install slack


# System settings
Tweaks -> Keyboard and Mouse -> Additional Layout Options -> Ctrl position -> Caps Lock as additional Ctrl
Tweaks -> Windows -> Window Focus -> Focus on Hover
Settings -> Power -> Screen Blank -> 15 minutes
Settings -> Accessibility -> Repeat Keys -> Delay/Speed more aggressive 
Settings -> Multitasking -> Hot Corner = true
Settings -> Multitasking -> Application Switching -> "Include applications from the current workspace only"
```


## Ubuntu General Setup
```bash
# add chrome
https://www.google.com/chrome/ # go to and download+install chrome
https://chromewebstore.google.com/detail/keyboard-navigator-for-go/ndlmonkfnjfeglacjljmmnjbklkmdjpm  # web-search-navigator
https://chromewebstore.google.com/detail/fast-scroll/ecnjcglleblahonnenpaiofkabfakgdi           # fast scroll
https://chromewebstore.google.com/detail/adblock-%E2%80%94-block-ads-acros/gighmmpiobklfepjocnamgkkbiglidom   # ad block
https://chromewebstore.google.com/detail/df-tube-new-distraction-f/kchgllkpfcggmdaoopkhlkbcokngahlg # DF Tube New (Distraction Free for YouTube™)

# Install cursor
# Download .deb from https://cursor.com/download
mkdir -p ~/.config/Cursor/User/
curl https://raw.githubusercontent.com/jstmn/r_scripts/refs/heads/master/vscode_keybindings.json > keybindings.json && mv keybindings.json ~/.config/Cursor/User/
curl https://raw.githubusercontent.com/jstmn/r_scripts/refs/heads/master/vscode_settings.json > settings.json && mv settings.json ~/.config/Cursor/User/

# add vscode
https://code.visualstudio.com/download # download + install
cd /tmp/
curl https://raw.githubusercontent.com/jstmn/r_scripts/refs/heads/master/vscode_settings.json > settings.json && mv settings.json ~/.config/Code/User/
curl https://raw.githubusercontent.com/jstmn/r_scripts/refs/heads/master/vscode_keybindings.json > keybindings.json && mv keybindings.json ~/.config/Code/User/

# Standard notes thing
snap connect standard-notes:password-manager-service

# Setup shell environment
echo "alias pbcopy='xclip -selection clipboard'" >> ~/.bashrc
echo "alias pbpaste='xclip -selection clipboard -o'" >> ~/.bashrc
echo "alias gb='git branch'" >> ~/.bashrc
echo "alias gs='git status'" >> ~/.bashrc
echo "alias gpushhead='git push origin HEAD'" >> ~/.bashrc
# echo 'alias gpullcurrent="git pull origin $(git branch --show-current)"' >> ~/.bashrc

# IF MACOS:
echo "set -g mouse on" >> ~/.tmux.conf
echo "set -g history-limit 50000" >> ~/.tmux.conf
echo "set -g history-limit 50000" >> ~/.tmux.conf
echo "set -g default-terminal 'tmux-256color'" >> ~/.tmux.conf
echo "set -ag terminal-overrides ',xterm-256color:RGB'" >> ~/.tmux.conf
# IF UBUNTU:
cd /tmp && curl -fsSL https://raw.githubusercontent.com/jstmn/r_scripts/refs/heads/master/.tmux.conf -o .tmux.conf && { [ -f ~/.tmux.conf ] && mv ~/.tmux.conf ~/.tmux.conf.bak; true; } && mv .tmux.conf ~/

printf '\n' >> ~/.zchrc && cat >> ~/.zchrc <<'EOF'
get_git_branch() {
  local branch upstream ahead behind sync_msg
  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null) || return
  [[ -n $branch && $branch != HEAD ]] || return

  # Compare against the configured upstream (usually origin/<branch>).
  # Uses local remote-tracking refs only — no network fetch.
  upstream=$(git rev-parse --abbrev-ref '@{upstream}' 2>/dev/null)
  if [[ -n $upstream ]]; then
    ahead=$(git rev-list --count "@{upstream}..HEAD" 2>/dev/null)
    behind=$(git rev-list --count "HEAD..@{upstream}" 2>/dev/null)
    if (( behind > 0 && ahead > 0 )); then
      sync_msg="behind by ${behind}, ahead by ${ahead}"
    elif (( behind > 0 )); then
      sync_msg="behind by ${behind}"
    elif (( ahead > 0 )); then
      sync_msg="ahead by ${ahead}"
    else
      sync_msg="up-to-date"
    fi
  else
    sync_msg="no upstream"
  fi

  print -r -- "%F{white}{${branch}:${sync_msg}}%f "
}
PS1='$(get_git_branch)'"$PS1"
alias gpullcurrent='git pull origin "$(git branch --show-current)"'
EOF



printf '\n' >> ~/.bashrc && cat >> ~/.bashrc <<'EOF'
get_git_branch() {
  local branch upstream ahead behind sync_msg
  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null) || return
  [[ -n $branch && $branch != HEAD ]] || return

  # Compare against the configured upstream (usually origin/<branch>).
  # Uses local remote-tracking refs only — no network fetch.
  upstream=$(git rev-parse --abbrev-ref '@{upstream}' 2>/dev/null)
  if [[ -n $upstream ]]; then
    ahead=$(git rev-list --count "@{upstream}..HEAD" 2>/dev/null)
    behind=$(git rev-list --count "HEAD..@{upstream}" 2>/dev/null)
    if (( behind > 0 && ahead > 0 )); then
      sync_msg="behind by ${behind}, ahead by ${ahead}"
    elif (( behind > 0 )); then
      sync_msg="behind by ${behind}"
    elif (( ahead > 0 )); then
      sync_msg="ahead by ${ahead}"
    else
      sync_msg="up-to-date"
    fi
  else
    sync_msg="no upstream"
  fi

  printf '\033[38;5;250m{%s:%s}\033[0m ' "$branch" "$sync_msg"
}
PS1='$(get_git_branch)'"$PS1"
alias gpullcurrent='git pull origin "$(git branch --show-current)"'
EOF


# Optional, set local data directories
echo "export WANDB_CACHE_DIR=/PATH/TO/CACHE" >> ~/.bashrc
echo "export WANDB_DATA_DIR=/PATH/TO/CACHE" >> ~/.bashrc
echo "export WANDB_DIR=/PATH/TO/CACHE" >> ~/.bashrc
echo "export WANDB_ARTIFACT_DIR=/PATH/TO/CACHE" >> ~/.bashrc
echo "export HF_HOME=/PATH/TO/CACHE" >> ~/.bashrc
echo "export UV_CACHE_DIR=/PATH/TO/CACHE" >> ~/.bashrc
echo "export CONDA_PKGS_DIRS=/PATH/TO" >> ~/.bashrc
echo "export CONDA_ENVS_PATH=/PATH/TO" >> ~/.bashrc
echo "export MS_ASSET_DIR=/PATH/TO" >> ~/.bashrc # maniskill sim assets

# Create a new PS1 from https://bash-prompt-generator.org/
#   note: use `${PS1_CMD1:+ ${PS1_CMD1}}` to only have 1 space if there is no git branch in the current directory

# Conda
cd
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p "$HOME/miniconda3"
rm Miniconda3-latest-Linux-x86_64.sh
# echo "source ~/miniconda3/etc/profile.d/conda.sh" >> ~/.bashrc

# Git / github
git config --global user.email "jsmorgan6@gmail.com"
git config --global user.name "Jeremy Morgan"
ssh-keygen -t ed25519 -C "jsmorgan6@gmail.com"
eval $(ssh-agent)
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
# then go to https://github.com/settings/ssh/new and add key


mkdir ~/Libraries
mkdir ~/Projects
```
