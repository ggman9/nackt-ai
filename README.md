# Nude AI – Website

Statische Seite: Fotos nackt machen mit **Qwen-Image-Edit 2511** über kostenlose Hugging-Face-Spaces, danach **Qwen-Image-Edit CPU** (unbegrenzt, langsamer) und **MyIMG** als letzter Fallback.

Live: https://ggman9.github.io/nackt-ai/

## Qwen-Guthaben (ZeroGPU)
- Anonym: 2 Min GPU-Zeit pro Tag und IP (Reset 24 h nach dem ersten Bild).
- Kosten pro Bild: 60 s bei den schnellen Spaces (linoyts Fast, jt65 NSFW-LoRA, multimodalart Fast), 120 s bei den xlarge-Spaces (BlueBuff & Co.).
- Die Seite nimmt deshalb zuerst die 60-s-Spaces und nutzt so das Restguthaben mehrfach.
- Der Rest (`Xs left` / `Try again in h:mm:ss` aus der Fehlermeldung) steht live in der Statuszeile.
- Optional: Hugging-Face-Token in den Einstellungen (5 Min/Tag mit kostenlosem HF-Konto). Der Token wird als Space-JWT (`?__sign=`) mitgeschickt, genau wie beim offiziellen Gradio-Client.
- Ist das ZeroGPU-Guthaben leer, springt **Qwen-CPU** (WeReCooking/Qwen-Image-Edit-CPU, Rapid-NSFW v23, ~512 px, kein Guthaben nötig) ein; MyIMG ist der letzte Fallback.
