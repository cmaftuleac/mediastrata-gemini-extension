# MediaStrata for Gemini CLI

Dub your videos into other languages from Gemini CLI. This extension connects Gemini CLI to
MediaStrata's remote MCP server at `https://mediastrata.pro/mcp`.

MediaStrata generates only dubbing audio: the translated speech of the speakers in your own video,
matched to the original timing and loudness. Your video itself is passed through unchanged.

## Install

```sh
gemini extensions install https://github.com/cmaftuleac/mediastrata-gemini-extension
```

## Sign in

The first time a MediaStrata tool runs, Gemini CLI opens MediaStrata's sign-in page (OAuth 2.1).
Sign in or create an account at https://mediastrata.pro, approve access, and you are connected.
To sign in again later, run `/mcp auth mediastrata` in Gemini CLI.

## What you can do

- Upload a video and the voice references for its speakers.
- Create a project, review and approve the transcript, cast a voice for each speaker.
- Get a price quote and start the dub; paying happens on mediastrata.pro.
- Follow the job and fetch the dubbed audio, video and subtitles for each language.

Full tool reference: https://mediastrata.pro/docs/mcp

## Try it on Glama

[![MediaStrata MCP connector](https://glama.ai/mcp/connectors/pro.mediastrata/mediastrata/badges/score.svg)](https://glama.ai/mcp/connectors/pro.mediastrata/mediastrata)

MediaStrata's server is listed on Glama: https://glama.ai/mcp/connectors/pro.mediastrata/mediastrata. There you can see its tools, test the server online in the [MCP Inspector](https://glama.ai/mcp/inspector), and check its security and quality score.

## Support

support@mediastrata.pro. Terms: https://mediastrata.pro/terms. Privacy: https://mediastrata.pro/privacy.
