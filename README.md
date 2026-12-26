# Hey, I’m Matt 👋

I build game bots, developer tools, and smart home hardware.

## Can Mario win when he sees the fight 100 ms late?

In [**Super Smash Bros. RL**](https://github.com/msteele3/super-smash-bros-rl), I built a Mario bot called Counterplay. Then I made it play with a six-frame delay. At 60 frames per second, that means every decision is based on what the fight looked like 100 ms ago.

| Bot | What Mario sees | Wins vs. level 9 CPUs |
| :--- | :--- | ---: |
| [Counterplay](https://huggingface.co/msteele3/smash-counterplay) | The current frame | **36 / 39** |
| [Tuned](https://huggingface.co/msteele3/smash-counterplay-tuned) | A delayed frame plus an estimate of where both fighters are now | **31 / 41** |

Those are separate offline tests. My favorite part is that you can retrain the six core predictors from **8,240 automated matches** without installing the game or an emulator.

[**Run the bot**](https://github.com/msteele3/super-smash-bros-rl#readme) · [Compare all five models](https://huggingface.co/collections/msteele3/smash-rl-counterplay-6b2d8a7770350b9df5cc33e0) · [Get the training data](https://huggingface.co/datasets/msteele3/smash-counterplay-data)

## Other things I’ve built

- [**Chromagraphic**](https://github.com/msteele3/chromagraphic) — Browse and edit ChromaDB collections without opening a Python notebook.
- [**Tapped In**](https://github.com/msteele3/tappedin) — Keep Instagram DMs and skip the feed with a Chrome extension.
- [**Smart light dial**](https://github.com/msteele3/waveshare-smart-light-dial) — Turn a Waveshare ESP32-S3 dial into a physical light control for Home Assistant.
