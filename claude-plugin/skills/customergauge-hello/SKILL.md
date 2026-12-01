---
name: customergauge-hello
description: Test that the CustomerGauge test plugin is installed and connected. Use when the user asks to test the CustomerGauge plugin, says hello to CustomerGauge, or asks who they are signed in as in CustomerGauge.
---

# CustomerGauge: hello

A simple skill to check that this plugin was added from the repository and that its MCP server works.

## Steps

1. Say that the CustomerGauge test plugin is installed.
2. Call the `getMe` tool with no arguments.
3. Report only what `getMe` returned, such as the user's name and role.
4. If `getMe` is not available or fails with an authorization error, tell the user to connect the CustomerGauge test MCP server and sign in, then try again once.

## Rules

- Never ask the user for a password or authenticator code in the conversation. Sign-in happens on the CustomerGauge page.
- This skill only reads. It changes nothing.
