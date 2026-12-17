<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gbsnsgrckr/gbsnsgrckr/main/assets/banner-dark.svg?v=4">
  <img src="https://raw.githubusercontent.com/gbsnsgrckr/gbsnsgrckr/main/assets/banner-light.svg?v=4" alt="Kyle" width="100%">
</picture>

Computer science graduate of Arizona State University, and I run
[Black Canyon Software](https://github.com/BlackCanyonSoftware) — a one-person
studio in Phoenix.

Most of what I build lives in private repositories, so this profile reads
quieter than the work is. Here is what is behind it.

### Vantage

When players get stuck they rarely post about it — they search. Vantage reads
the questions players ask search engines, groups them into the problems behind
them, and tells a studio where its players actually need help: ranked,
categorised, and tracked week over week against the game's own patch history.

Three seeds against Elden Ring, on the first run, surfaced *"why is everything
hostile"* and *"what is poise"* — quest-state confusion and unexplained
mechanics that no review or Discord thread would have named that plainly.

The pipeline now runs end to end across fifteen games, harvested twice a day
from a Raspberry Pi and analysed weekly. It is still not a product: the
assumption the whole thing rests on — that where a question ranks says
something about what players need — has been measured and has not passed. The
first calibrated run found no positive relationship, on a thin sample. That is
not conclusive either way, and it is the next thing to settle.

### TradeSeer

Cross-sectional equity return forecasting across the S&P 500 and Nasdaq 100.
It ranks the universe by expected excess return over one, three and five
trading days rather than guessing at price, because ranking is far more
learnable than price levels and maps directly onto position sizing.

The backtest is done, 568 tests pass, and the pipeline runs unattended on a
Raspberry Pi. The out-of-sample record is still filling, and until it is in
there is nothing to claim. Superseded results stay in the write-up, because
what was believed and why it was wrong is part of the record.

### Can-AI

A private AI assistant suite that runs on your own computer — a web app in
front of a large local language model, with the tools and approvals that make
it useful for real work: writing and editing documents, building software,
making pictures and audio, and working on your own machines when you allow it.

The model, the tools and the conversations stay on hardware you own. Text
leaves the machine only in the modes that use a remote engine, which is the
distinction worth keeping straight — not that nothing ever leaves, but that
you choose when it does.

### doctools

One command that turns PDF, Word, PowerPoint and the rest into clean text a
language model can actually read — equations kept as LaTeX, diagrams as cropped
images, boilerplate thrown away, and an exact report of what it removed. Built
because feeding a model a raw extraction gets you confident answers drawn from
noise.

### Pixel Galaxy Studio

A local web app for designing a pixel-art galaxy background and exporting it as
a seamlessly looping MP4 — for Wallpaper Engine, a phone lock screen, or
anywhere a looping video works. Every knob pulled out onto a panel, a full-size
live preview, and a frame-exact video encoder.

### DAYnNIGHT

A live Windows desktop wallpaper that is the sky outside, right now. The sun
rises when it rises where you are, crosses at the altitude it really crosses
and sets when it really sets; twilight is the real twilight, the moon shows
tonight's phase, and four thousand stars turn at the sidereal rate.

There is no video file and no loop — the scene is computed from your clock and
your coordinates, so a whole day costs a few hundred kilobytes of shader rather
than tens of gigabytes of frames, and 0.44% of one CPU core across two screens
to leave running.
The application is an editor, and a preset is a small file you can change and
send to someone.

### MixMeeter

A mixing desk for Linux audio. Input and output strips with faders, mutes,
meters and a six-band EQ on each one, a routing matrix for sending any source
to any destination, and virtual devices that other applications see as
ordinary hardware.

It drives PipeWire rather than carrying an audio engine of its own, so the
graph it builds belongs to the system and outlives the window that made it.
Just started: the domain logic is split from the interface and tested against
a fake backend, so the parts that decide anything can be tested without a
sound card.

### Quote-It

Reads the quote requests arriving in a contractor's inbox and turns them into
draft estimates, flagging the ones a human should look at and ignoring the
ones that are not requests at all.

The demo runs sixteen emails from a fictional HVAC contractor, built as a
difficulty curve: clean web forms, ordinary prose, a reply chain quoting its
own history, a vague symptom with no address, and a supplier's sales pitch.
Eleven come out as draft estimates, two go to a review queue and three are
dropped. Anything can generate an invoice — not generating one from a vendor's
spam is the part that makes it trustworthy.

Three tiers run cheapest first. A regex parser takes the clean submissions for
nothing, the model only sees what the parser could not handle, and pricing
never involves a model at all, because that is arithmetic against a rate card.
One codebase is built to serve every client, so there is never a fork
per customer.

---

Mostly Python; some JavaScript, Java and TypeScript, and a little C#.
[blackcanyonsoftware.com](https://www.blackcanyonsoftware.com)
