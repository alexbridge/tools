SHELL := /usr/bin/env bash

.DEFAULT:
_recipe-list:
	@recipe=$$(grep -oE '^[a-z][a-zA-Z0-9-]+:' Makefile | tr -d ':' | \
	fzf --preview 'make --silent -n {} | head -n 5' --preview-window=50%:down); \
	[[ -n "$$recipe" ]] && make --silent $$recipe

apt-base:
	ansible-playbook apt/apt-base.yml --ask-become-pass
apt-git:
	ansible-playbook apt/apt-git.yml --ask-become-pass
user-local:
	ansible-playbook user/user-local.yml --ask-become-pass
user-local-env:
	ansible-playbook user/user-local.yml --ask-become-pass --tags env
user-git:
	ansible-playbook user/user-git.yml --ask-become-pass
user-git-aliases:
	ansible-playbook user/user-git.yml --ask-become-pass --tags aliases
user-projects:
	ansible-playbook user/user-projects.yml --ask-become-pass
apps-npm-nodejs:
	ansible-playbook apps/apps-nodejs.yml
apps-npm-globals:
	ansible-playbook apps/apps-npm-globals.yml
apps-bcompare:
	ansible-playbook apps/apps-bcompare.yml --ask-become-pass
apps-chrome:
	ansible-playbook apps/apps-chrome.yml --ask-become-pass
apps-bruno-install:
	ansible-playbook apps/apps-bruno.yml --ask-become-pass --tags install
apps-bruno-alias:
	ansible-playbook apps/apps-bruno.yml --ask-become-pass --tags alias
apps-bruno-uninstall:
	ansible-playbook apps/apps-bruno.yml --ask-become-pass --tags uninstall
nix-install:
	ansible-playbook nix/nix-flake.yml --ask-become-pass --tags install
nix-flakes:
	ansible-playbook nix/nix-flake.yml --ask-become-pass --tags flakes
nix-uninstall:
	ansible-playbook nix/nix-flake.yml --ask-become-pass --tags uninstall
apps-docker:
	ansible-playbook docker/apps-docker.yml --ask-become-pass
docker-reset-overlay2:
	ansible-playbook docker/reset-overlay2.yml --ask-become-pass
apps-tilix:
	ansible-playbook apps/apps-tilix.yml --ask-become-pass
apps-vscode:
	ansible-playbook apps/apps-vscode.yml --ask-become-pass
apps-antigravity:
	ansible-playbook apps/apps-antigravity.yml --ask-become-pass
apps-antigravity-cli-install:
	ansible-playbook apps/apps-antigravity-cli.yml --ask-become-pass --tags install
apps-antigravity-cli-uninstall:
	ansible-playbook apps/apps-antigravity-cli.yml --ask-become-pass --tags uninstall
apps-wsl:
	ansible-playbook apps/apps-wsl.yml --ask-become-pass
apps-common-install:
	ansible-playbook apps/apps-common.yml --ask-become-pass --tags install
apps-common-uninstall:
	ansible-playbook apps/apps-common.yml --ask-become-pass --tags uninstall
apps-intellij-install:
	ansible-playbook apps/apps-intellij.yml --ask-become-pass --tags install
apps-intellij-uninstall:
	ansible-playbook apps/apps-intellij.yml --ask-become-pass --tags uninstall
apps-intellij-app:
	ansible-playbook apps/apps-intellij.yml --ask-become-pass --tags intellij
apps-intellij-slice:
	ansible-playbook apps/apps-intellij.yml --ask-become-pass --tags systemctl
apps-intellij-alias:
	ansible-playbook apps/apps-intellij.yml --ask-become-pass --tags alias
apps-java21:
	ansible-playbook apps/apps-java21.yml --ask-become-pass
apps-sdkman:
	ansible-playbook apps/apps-sdkman.yml
apps-sdkman-gradle:
	ansible-playbook apps/apps-sdkman.yml --tags gradle
