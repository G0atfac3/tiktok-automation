# TikTok Automation

AI-powered TikTok content system. Generates hooks, creates slides, adds voiceover, posts automatically.

## What It Does

- Researches trending hooks
- Generates 6-slide carousel content
- Creates AI voiceover with ElevenLabs
- Posts to TikTok via Postiz
- Tracks performance

## Setup

```bash
export TIKTOK_COOKIES="your_cookies"
export POSTIZ_API_KEY="your_postiz_key"
export OPENAI_API_KEY="your_openai_key"
```

## Usage

```bash
python generate_slides.py --topic "fitness tips"
python post.py
```
