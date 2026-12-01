# @pegora/biome-config

> Shared Biome configuration

[![Publish](https://github.com/pegoraio/biome-config/actions/workflows/publish.yml/badge.svg)](https://github.com/pegoraio/biome-config/actions/workflows/publish.yml)
[![npm version](https://img.shields.io/npm/v/@pegora/biome-config.svg?logo=npm&color=brightgreen)](https://www.npmjs.com/package/@pegora/biome-config)
[![Downloads](https://img.shields.io/npm/dt/@pegora/biome-config?logo=npm)](https://www.npmjs.com/package/@pegora/biome-config)
[![JSR](https://jsr.io/badges/@pegora/biome-config)](https://jsr.io/@pegora/biome-config)
[![JSR Total Downloads](https://jsr.io/badges/@pegora/biome-config/total-downloads)](https://jsr.io/@pegora/biome-config)
[![JSR Score](https://jsr.io/badges/@pegora/biome-config/score)](https://jsr.io/@pegora/biome-config)

## Installation

```bash
npm install -D @biomejs/biome @pegora/biome-config
```

## Usage

Create a biome.json file in your project:

```json
{ "extends": ["@pegora/biome-config"] }
```

That's it 🎉

## Available Presets

### `@pegora/biome-config`

Main default configuration.

```json
{
  "extends": ["@pegora/biome-config"]
}
```

### `@pegora/biome-config/off-fmt`

Disables the formatter and keeps linting enabled.

```json
{
  "extends": ["@pegora/biome-config/off-fmt"]
}
```
