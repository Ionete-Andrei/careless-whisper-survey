# Careless Whisper: Technical Survey

A technical survey of the "Careless Whisper" attack (Gegenhuber et al., RAID 2025), exploring how delivery receipts in WhatsApp and Signal can be exploited for silent user monitoring, OS fingerprinting, and resource exhaustion.

Written for the fantastic **Operating Systems Design and Security** course at the amazing University of Bucharest (M.Sc. Security and Applied Logic).

## Contents

- [`Careless_Whisper_Review.pdf`](Careless_Whisper_Review.pdf) -> Full survey paper
- [`Careless Whisper Survey Slides.pdf`](Careless%20Whisper%20Survey%20Slides.pdf) -> Slides Presentation

## Credit Where Credit Is Due

This is a survey, not original research. All the clever work such as discovering the silent probing vectors, mapping out the RTT signatures, fingerprinting multi-device setups, responsibly disclosing to Meta and Signal, was done by Gegenhuber et al. I just read their paper, got completely nerd-sniped by it, and wrote this to explain it to others.

If you find this interesting, I highly encourage you to go read the real thing:

> G. K. Gegenhuber, M. Günther, M. Maier, A. Judmayer, F. Holzbauer, P. E. Frenzel, and J. Ullrich, **"Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers"**, RAID 2025
> 
> [https://arxiv.org/abs/2411.11194](https://arxiv.org/abs/2411.11194)

The same amazing researchers also published work on WhatsApp enumeration and prekey vulnerabilities and they're absolutely worth following if you're into messaging security:

- [Hey there! You are using WhatsApp: Enumerating Three Billion Accounts for Security and Privacy](https://arxiv.org/abs/2511.20252) (NDSS 2026)
- [Prekey Pogo: Investigating Security and Privacy Issues in WhatsApp's Handshake Mechanism](https://arxiv.org/abs/2504.07323v1) (USENIX WOOT 2025)