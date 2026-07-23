# Ubuntu 手动配置 Zsh + Oh My Zsh（最新版）

适用系统：Ubuntu 22.04 / 24.04。目标是在新电脑手动下载最新版本，配置出与当前电脑相同的核心 Zsh 使用体验。

不会复制：

- API Key、密码或其他密钥。
- `~/.zsh_history`，它可能包含敏感命令参数。
- NVM、ROS 2 Jazzy、Qt Creator；这些需要在新机器按需自行安装。

## 1. 安装基础软件

```bash
sudo apt update
sudo apt install -y zsh git curl command-not-found
```

作用：

- `zsh`：目标 shell，要求 5.9 或更高版本。
- `git`：下载 Oh My Zsh 与插件。
- `curl`：后续安装 NVM 等工具时使用。
- `command-not-found`：提示未知命令对应的 Ubuntu 软件包。

验证：

```bash
zsh --version
git --version
```

## 2. 下载 Oh My Zsh

```bash
git clone https://github.com/ohmyzsh/ohmyzsh.git "$HOME/.oh-my-zsh"
test -f "$HOME/.oh-my-zsh/themes/eastwood.zsh-theme" && echo "eastwood theme: OK"
```

以上命令不会改变默认 shell，也不会覆盖 `~/.zshrc`。若 `~/.oh-my-zsh` 已存在，先检查是否有旧配置需要保留。

## 3. 下载三个插件

```bash
ZSH_CUSTOM="$HOME/.oh-my-zsh/custom"
mkdir -p "$ZSH_CUSTOM/plugins"

git clone https://github.com/zsh-users/zsh-autosuggestions.git \
  "$ZSH_CUSTOM/plugins/zsh-autosuggestions"
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  "$ZSH_CUSTOM/plugins/zsh-syntax-highlighting"
git clone https://github.com/zsh-users/zsh-history-substring-search.git \
  "$ZSH_CUSTOM/plugins/zsh-history-substring-search"
```

功能：

- `zsh-autosuggestions`：根据历史给出灰色建议。
- `zsh-syntax-highlighting`：输入时进行语法高亮。
- `zsh-history-substring-search`：按已输入内容匹配历史命令。

验证：

```bash
for plugin in zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search; do
  test -d "$ZSH_CUSTOM/plugins/$plugin/.git" && echo "$plugin: OK"
done
```

## 4. 创建 custom 配置文件

创建目录：

```bash
mkdir -p "$HOME/.oh-my-zsh/custom"
```

### `~/.oh-my-zsh/custom/aliases.zsh`

```zsh
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias alert='notify-send --urgency=low -i "$( [ $? = 0 ] && echo terminal || echo error )" "$(fc -ln -1)"'
```

### `~/.oh-my-zsh/custom/dircolors.zsh`

```zsh
if [ -x /usr/bin/dircolors ]; then
  test -r "$HOME/.dircolors" && eval "$(dircolors -b "$HOME/.dircolors")" || eval "$(dircolors -b)"
  alias ls='ls --color=auto'
  alias grep='grep --color=auto'
  alias fgrep='fgrep --color=auto'
  alias egrep='egrep --color=auto'
fi
```

### `~/.oh-my-zsh/custom/keybindings.zsh`

```zsh
# Ctrl+→ 按词接受建议；输入部分命令后，↑/↓ 搜索匹配历史。
bindkey '^[[1;5C' forward-word
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down
```

## 5. 配置 `~/.zshrc`

先备份新机器已有的配置，避免覆盖：

```bash
test -f "$HOME/.zshrc" && cp "$HOME/.zshrc" "$HOME/.zshrc.backup.$(date +%Y%m%d-%H%M%S)"
```

然后将以下内容写入 `~/.zshrc`：

```zsh
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="eastwood"

plugins=(git zsh-autosuggestions history-substring-search command-not-found zsh-syntax-highlighting)
source "$ZSH/oh-my-zsh.sh"

HISTFILE="$HOME/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000
setopt HIST_IGNORE_DUPS
setopt SHARE_HISTORY

# 若 .bash_aliases 使用 Bash 专有语法，请删除这段。
if [ -f "$HOME/.bash_aliases" ]; then
  source "$HOME/.bash_aliases"
fi

# 先在新机器安装 NVM，再启用。
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && source "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && source "$NVM_DIR/bash_completion"

# 先安装 ROS 2 Jazzy，再启用。
if [ -f /opt/ros/jazzy/setup.zsh ]; then
  source /opt/ros/jazzy/setup.zsh
fi

# Qt Creator 目录存在时才加入 PATH。
if [ -d "$HOME/Qt/Tools/QtCreator/bin" ]; then
  path+=("$HOME/Qt/Tools/QtCreator/bin")
fi
path+=("$HOME/.local/bin")

# 私密配置不放进 .zshrc。
[ -r "$HOME/.config/zsh/secrets.zsh" ] && source "$HOME/.config/zsh/secrets.zsh"
```

## 6. 单独保存密钥

如需 Kimi Coding/Claude，在新机器创建 `~/.config/zsh/secrets.zsh`：

```zsh
export ANTHROPIC_BASE_URL='https://api.kimi.com/coding/'
export ANTHROPIC_API_KEY='填写新机器自己的密钥'
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=262144
```

设置权限：

```bash
mkdir -p "$HOME/.config/zsh"
chmod 700 "$HOME/.config/zsh"
chmod 600 "$HOME/.config/zsh/secrets.zsh"
```

不要把该文件提交到仓库、发送到聊天记录或放入共享目录。

## 7. 设置 Zsh 为默认 shell

先检查系统是否允许使用 Zsh：

```bash
grep -Fx /usr/bin/zsh /etc/shells
```

确认输出 `/usr/bin/zsh` 后执行：

```bash
chsh -s /usr/bin/zsh
```

这会修改当前用户的默认登录 shell，通常需要输入密码。完成后重新登录或重开终端。

## 8. 验证

在新的 Zsh 终端执行：

```zsh
echo "$ZSH"
echo "$ZSH_THEME"
print -l -- "${plugins[@]}"
alias ll la l
bindkey '^[[1;5C'
bindkey '^[[A'
bindkey '^[[B'
zsh -n "$HOME/.zshrc"
```

预期：

- `$ZSH` 指向 `~/.oh-my-zsh`，主题是 `eastwood`。
- 插件列表含 `git`、三个第三方插件和 `command-not-found`。
- `ll`、`la`、`l` 是 `ls` 别名。
- `Ctrl+→` 绑定到 `forward-word`，按词接受建议；`↑/↓` 绑定到历史搜索。
- `zsh -n` 无输出且成功返回。

若 Ctrl+→ 无效，终端可能使用不同转义序列：运行 `cat`，按一次 Ctrl+→，记录显示内容；按 Ctrl+C 退出，再替换 `keybindings.zsh` 第一条 `bindkey` 的按键序列。

## 9. 更新

以下命令会下载最新上游代码。更新前关闭正在使用 Zsh 的终端：

```bash
git -C "$HOME/.oh-my-zsh" pull --ff-only
git -C "$HOME/.oh-my-zsh/custom/plugins/zsh-autosuggestions" pull --ff-only
git -C "$HOME/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting" pull --ff-only
git -C "$HOME/.oh-my-zsh/custom/plugins/zsh-history-substring-search" pull --ff-only
```

最新版通常更方便；若更新后行为变化，在对应目录执行 `git log -1` 记录提交号，再排查或回退。
## 10. 当前 `.zshrc` 完整复制版

下面是当前机器的 `.zshrc` 完整配置。它以本章节为准；唯一被替换的是 Kimi 使用的 API Key，请在新机器中自行填写。

```zsh
# If you come from bash you might have to change your $PATH.
# export PATH=$HOME/bin:$HOME/.local/bin:/usr/local/bin:$PATH

# Path to your Oh My Zsh installation.
export ZSH="$HOME/.oh-my-zsh"

# Set name of the theme to load --- if set to "random", it will
# load a random theme each time Oh My Zsh is loaded, in which case,
# to know which specific one was loaded, run: echo $RANDOM_THEME
# See https://github.com/ohmyzsh/ohmyzsh/wiki/Themes
ZSH_THEME="eastwood"

# Set list of themes to pick from when loading at random
# Setting this variable when ZSH_THEME=random will cause zsh to load
# a theme from this variable instead of looking in $ZSH/themes/
# If set to an empty array, this variable will have no effect.
# ZSH_THEME_RANDOM_CANDIDATES=( "robbyrussell" "agnoster" )

# Uncomment the following line to use case-sensitive completion.
# CASE_SENSITIVE="true"

# Uncomment the following line to use hyphen-insensitive completion.
# Case-sensitive completion must be off. _ and - will be interchangeable.
# HYPHEN_INSENSITIVE="true"

# Uncomment one of the following lines to change the auto-update behavior
# zstyle ':omz:update' mode disabled  # disable automatic updates
# zstyle ':omz:update' mode auto      # update automatically without asking
# zstyle ':omz:update' mode reminder  # just remind me to update when it's time

# Uncomment the following line to change how often to auto-update (in days).
# zstyle ':omz:update' frequency 13

# Uncomment the following line if pasting URLs and other text is messed up.
# DISABLE_MAGIC_FUNCTIONS="true"

# Uncomment the following line to disable colors in ls.
# DISABLE_LS_COLORS="true"

# Uncomment the following line to disable auto-setting terminal title.
# DISABLE_AUTO_TITLE="true"

# Uncomment the following line to enable command auto-correction.
# ENABLE_CORRECTION="true"

# Uncomment the following line to display red dots whilst waiting for completion.
# You can also set it to another string to have that shown instead of the default red dots.
# e.g. COMPLETION_WAITING_DOTS="%F{yellow}waiting...%f"
# Caution: this setting can cause issues with multiline prompts in zsh < 5.7.1 (see #5765)
# COMPLETION_WAITING_DOTS="true"

# Uncomment the following line if you want to disable marking untracked files
# under VCS as dirty. This makes repository status check for large repositories
# much, much faster.
# DISABLE_UNTRACKED_FILES_DIRTY="true"

# Uncomment the following line if you want to change the command execution time
# stamp shown in the history command output.
# You can set one of the optional three formats:
# "mm/dd/yyyy"|"dd.mm.yyyy"|"yyyy-mm-dd"
# or set a custom format using the strftime function format specifications,
# see 'man strftime' for details.
# HIST_STAMPS="mm/dd/yyyy"

# Would you like to use another custom folder than $ZSH/custom?
# ZSH_CUSTOM=/path/to/new-custom-folder

# Which plugins would you like to load?
# Standard plugins can be found in $ZSH/plugins/
# Custom plugins may be added to $ZSH_CUSTOM/plugins/
# Example format: plugins=(rails git textmate ruby lighthouse)
# Add wisely, as too many plugins slow down shell startup.
plugins=(git zsh-autosuggestions history-substring-search command-not-found zsh-syntax-highlighting)

source $ZSH/oh-my-zsh.sh

# User configuration

# 历史记录
HISTFILE="$HOME/.zsh_history"
HISTSIZE=10000
SAVEHIST=10000
setopt HIST_IGNORE_DUPS
setopt SHARE_HISTORY

# 兼容已有 bash 别名文件
if [ -f "$HOME/.bash_aliases" ]; then
  source "$HOME/.bash_aliases"
fi

# NVM
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && source "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && source "$NVM_DIR/bash_completion"

# ROS 2 Jazzy
if [ -f /opt/ros/jazzy/setup.zsh ]; then
  source /opt/ros/jazzy/setup.zsh
fi

#zsh自动补全设置
autoload -U compinit
compinit
autoload -U bashcompinit
bashcompinit
eval "$(register-python-argcomplete ros2)"

export PATH=$PATH:$HOME/Qt/Tools/QtCreator/bin
export PATH="$PATH:$HOME/.local/bin"


export ANTHROPIC_BASE_URL=https://api.kimi.com/coding/
export ANTHROPIC_API_KEY=<YOUR_KIMI_API_KEY>
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=262144



# Terminal proxy
proxy_on() {
  export HTTP_PROXY=http://127.0.0.1:7890
  export HTTPS_PROXY=http://127.0.0.1:7890
  export ALL_PROXY=socks5://127.0.0.1:7890

  export http_proxy=$HTTP_PROXY
  export https_proxy=$HTTPS_PROXY
  export all_proxy=$ALL_PROXY

  # echo "Terminal proxy enabled: 127.0.0.1:7890"
}

proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
  unset http_proxy https_proxy all_proxy

#  echo "Terminal proxy disabled"
}

proxy_on
