# Sound credits - Turbo Havoc City

No paid service, no downloaded sound file and no sample pack was used. Everything is rendered on this PC by the scripts in `tools/audio/`.

| Ingredient | What it is | Licence |
|---|---|---|
| earshot 1.0 catalogue | parts are computed at request time; the realistic ones come from models learned from public-domain recordings | its output is free to use, also commercially, without credit |
| `dsp.py`, `inst.py`, `music.py` | our own synthesis, mixing and composition (Python, numpy, scipy) | made for this game |
| Kokoro-82M v1.0 (hexgrad), run offline | text-to-speech for all voices, the "hoi" shouts and the market babble | Apache-2.0 (https://huggingface.co/hexgrad/Kokoro-82M) |
| WORLD (pyworld) | pitch and body-size changes of the voices | modified BSD / MIT, tool only |
| espeak-ng | Hindi text to phonemes | GPL-3.0, tool only, not shipped |

Piper Hindi voices were checked and not used: pratham and priyamvada name a CC BY-NC-SA dataset (no commercial use), rohan has an IIT Madras licence with resale limits.

## Effects and loops

| File | Built from |
|---|---|
| count.mp3 |  own synthesis and mix (`sfx.py`) |
| go.mp3 | earshot: whoosh/fast; plus own synthesis and mix (`sfx.py`) |
| click.mp3 | earshot: knock/wood, tick/key; plus own synthesis and mix (`sfx.py`) |
| back.mp3 | earshot: knock/wood, toggle/key_up; plus own synthesis and mix (`sfx.py`) |
| buy.mp3 | earshot: cash_register/open, coins/handful; plus own synthesis and mix (`sfx.py`) |
| coin.mp3 | earshot: coin/flip; plus own synthesis and mix (`sfx.py`) |
| box.mp3 | earshot: break/crate, knock/hollow, party_popper/pop, sparkle/burst; plus own synthesis and mix (`sfx.py`) |
| kite.mp3 | earshot: note/celesta, wings/flap; plus own synthesis and mix (`sfx.py`) |
| crash1.mp3 | earshot: can/drop, car_door/slam, hammer/drop, metal/drop, nail/drop, tick/metal; plus own synthesis and mix (`sfx.py`) |
| crash2.mp3 | earshot: break/crate, can/drop, car_trunk/slam, metal/drop, nail/drop, saucepan/hit, tick/metal; plus own synthesis and mix (`sfx.py`) |
| crash3.mp3 | earshot: can/drop, car_door/slam, explosion/near, gate/metal, glass/break, metal/drop, nail/drop, tick/metal; plus own synthesis and mix (`sfx.py`) |
| glass.mp3 | earshot: break/glass, bulb/burst, glass/break, glass/clink, glass/tap; plus own synthesis and mix (`sfx.py`) |
| scrape.mp3 | earshot: car_door/slam, dice/throw, knife/slice, knock/hollow, land/wood, step/floorboard, sword/draw, tick/wood, twigs/snap; plus own synthesis and mix (`sfx.py`) |
| wood1.mp3 | earshot: break/crate, dice/throw, knock/hollow, land/wood, step/floorboard, tick/wood, twigs/snap; plus own synthesis and mix (`sfx.py`) |
| wood2.mp3 | earshot: break/crate, dice/throw, door/slam, knock/hollow, land/wood, step/floorboard, tick/wood, tree/fall, twigs/snap; plus own synthesis and mix (`sfx.py`) |
| fruit.mp3 | earshot: apple/bite, apple/drop, ball/bounce, splash/small, step/mud; plus own synthesis and mix (`sfx.py`) |
| pot.mp3 | earshot: break/rock, knock/hollow, plate/break, plate/ceramic, step/gravel; plus own synthesis and mix (`sfx.py`) |
| cage.mp3 | earshot: can/drop, car_door/slam, chain/rattle, gate/metal, tick/metal; plus own synthesis and mix (`sfx.py`) |
| hen1.mp3 | earshot: chicken/cluck, parrot/squawk, wings/flap; plus own synthesis and mix (`sfx.py`) |
| hen2.mp3 | earshot: chicken/cluck, parrot/squawk, rooster/crow, wings/flap; plus own synthesis and mix (`sfx.py`) |
| launch.mp3 | earshot: cap_gun/shot, fire/whoosh; plus own synthesis and mix (`sfx.py`) |
| boom1.mp3 | earshot: explosion/huge, explosion/near, fire/camp; plus own synthesis and mix (`sfx.py`) |
| boom2.mp3 | earshot: cap_gun/shot, explosion/big, explosion/near; plus own synthesis and mix (`sfx.py`) |
| atom_fall.mp3 |  own synthesis and mix (`sfx.py`) |
| atom_boom.mp3 | earshot: break/rock, explosion/big, explosion/far, explosion/huge, explosion/near, land/dirt, metal/drop, thunder/crack, thunder/roll; plus own synthesis and mix (`sfx.py`) |
| atom_siren.mp3 |  own synthesis and mix (`sfx.py`) |
| chakri.mp3 | earshot: fire/large; plus own synthesis and mix (`sfx.py`) |
| ping.mp3 | earshot: anvil/strike, cap_gun/shot, coin/bright; plus own synthesis and mix (`sfx.py`) |
| splat.mp3 | earshot: balloon/burst, drip/bloop, splash/small, step/mud, water/drop; plus own synthesis and mix (`sfx.py`) |
| oil.mp3 | earshot: drain/gurgle, step/mud; plus own synthesis and mix (`sfx.py`) |
| dhol_hit.mp3 | earshot: bass_drum/orchestral, boom/heavy; plus own synthesis and mix (`sfx.py`) |
| shield.mp3 | earshot: pot_lid/set; plus own synthesis and mix (`sfx.py`) |
| block.mp3 | earshot: anvil/strike, clash/sword, whoosh/fast; plus own synthesis and mix (`sfx.py`) |
| lock.mp3 |  own synthesis and mix (`sfx.py`) |
| warn.mp3 |  own synthesis and mix (`sfx.py`) |
| splash.mp3 | earshot: splash/big, splash/plunge, splash/small, waves/rocks; plus own synthesis and mix (`sfx.py`) |
| land.mp3 | earshot: bed/creak, car_door/slam, car_trunk/slam, chain/rattle, land/heavy; plus own synthesis and mix (`sfx.py`) |
| fix.mp3 | earshot: bell/desk, dumbbell/place, ratchet/wrench; plus own synthesis and mix (`sfx.py`) |
| josh.mp3 | earshot: fire/whoosh, lion/roar; plus own synthesis and mix (`sfx.py`) |
| whoosh.mp3 | earshot: whoosh/heavy, whoosh/pass; plus own synthesis and mix (`sfx.py`) |
| revive.mp3 |  own synthesis and mix (`sfx.py`) |
| skid.mp3 | earshot: tyres/screech; plus own synthesis and mix (`sfx.py`) |
| wind.mp3 | earshot: wind/open; plus own synthesis and mix (`sfx.py`) |
| sea.mp3 | earshot: bell/bike, door/creak, ship_horn/blast, water/plop, waves/rocks, waves/sand; plus own synthesis and mix (`sfx.py`) |
| bazaar.mp3 | earshot: bell/bike, bicycle_bell/ring, cafe/busy, car_horn/honk, chicken/cluck, city/street, coins/handful, cutlery/plate, dog/small, hammer/nail, pot/clang; plus own synthesis and mix (`sfx.py`); market voices: Kokoro |
| siren.mp3 |  own synthesis and mix (`sfx.py`) |
| nitro.mp3 | earshot: fire/large, rocket/launch; plus own synthesis and mix (`sfx.py`) |

## Music (original compositions, one shared theme)

| File | Notes |
|---|---|
| race.mp3 | 140 bpm, D, 40 bars, 68.57 s loop |
| final.mp3 | same theme, 160 bpm, E, 20 bars, 30 s loop |
| menu.mp3 | relaxed relative of the theme, 96 bpm, 16 bars, 40 s loop |
| win.mp3 / lose.mp3 | fanfare and comic loss from the same instruments |

Instruments: own synthesis (dhol, tabla, tumbi, shehnai-like reed, brass, bansuri, santoor, bass). Drum bodies, claps, hats and shakers are layered with earshot catalogue drums; the shouts are Kokoro; the win crowd is earshot crowd/cheer.

## Voices (synthetic, not real people)

| File | Line | Kokoro voices blended |
|---|---|---|
| v_aam_1.mp3 | मीठे आम ले लो! | hm_omega, em_alex |
| v_sabzi_1.mp3 | ताज़ी सब्ज़ी! | hm_psi, am_puck |
| v_murgi_1.mp3 | अरे मेरी मुर्गी! | hf_beta, bf_emma |
| v_chai_1.mp3 | गरम चाय! | hm_psi, am_echo |
| v_kulfi_1.mp3 | ठंडी कुल्फ़ी! | hm_omega, am_santa |
| v_angry_1.mp3 | अरे अंधे हो क्या! | hm_omega, am_fenrir |
| v_angry_2.mp3 | मेरा ठेला तोड़ दिया! | hm_psi, bm_george |
| v_angry_3.mp3 | पैसे कौन देगा! | hf_beta, af_kore |
| v_angry_4.mp3 | रुक, अभी बताता हूँ! | hm_omega, am_onyx |
| v_scared_1.mp3 | बचो बचो! | hf_alpha, af_jessica |
| v_scared_2.mp3 | अरे बाप रे! | hm_psi, am_liam |
| v_cheer_1.mp3 | शाबाश! | hm_omega, am_adam |
| v_cheer_2.mp3 | और तेज़! | hf_alpha, af_sky |
| v_me_1.mp3 | मुझे तो जीतना ही है! | hm_psi, am_michael |
| v_me_2.mp3 | अब देखो मेरा कमाल! | hm_psi, am_michael |
| v_me_3.mp3 | छोड़ूँगा नहीं! | hm_psi, am_michael |
| v_me_4.mp3 | ये लो! | hm_psi, am_michael |
| v_bijli_1.mp3 | मोड़ मेरा है, बेटा! | hf_beta, bf_isabella |
| v_rani_1.mp3 | रॉकेट रानी आ गई! | hf_alpha, af_nova |
| v_dada_1.mp3 | हट जा सामने से! | hm_omega, am_onyx |
| v_mausi_1.mp3 | निशाना पक्का है! | hf_beta, af_alloy |
| v_chacha_1.mp3 | रास्ता बंद है भाई! | hm_omega, am_santa |
| v_didi_1.mp3 | ड्रिफ्ट देखो मेरी! | hf_alpha, af_jessica |
| v_rustam_1.mp3 | अब आया मज़ा! | hm_psi, bm_fable |
| v_toofan_1.mp3 | तूफ़ान से टकराओगे? | hm_omega, am_onyx |
| v_hit_1.mp3 | अरे मेरी गाड़ी! | hm_psi, am_eric |
| v_hit_2.mp3 | बदला लूँगा! | hm_omega, am_liam |
| v_ann_atom.mp3 | एटॉमिक बॉम्ब! भागो! | hm_omega, am_fenrir |
| v_ann_last.mp3 | आख़िरी लैप! | hm_omega |
| v_ann_first.mp3 | पहला नंबर! | hm_omega, am_fenrir |
| v_ann_win.mp3 | जीत गए! | hm_omega, am_fenrir |

## Not made by this audio pass

- horn.mp3: two-tone horn made with ffmpeg tones on this PC, own work.

## Loops

`loops.json` gives loopStart / loopEnd in seconds. Each loop file is the loop plus its first 0.25 s again, so the points stay seamless even if a browser keeps the MP3 encoder delay. Start playing at 0.
