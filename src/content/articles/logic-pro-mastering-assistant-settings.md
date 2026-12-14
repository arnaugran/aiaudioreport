---
title: "Logic Pro Mastering Assistant: What Its Settings Actually Do"
description: "Logic's Mastering Assistant sits near -14 LUFS at centre and limits to -1 dBTP. What each control changes, and the bounce setting that can undo it."
pubDate: 2026-12-14
byline: "Arnau Gran i Romero"
basis: documentation
tags: ["mastering", "DAWs", "Logic Pro", "workflow"]
faq:
  - q: "What LUFS does Logic Mastering Assistant master to?"
    a: "Apple's user guide says that with the Loudness knob at its centre position the output typically registers at around -14 LUFS integrated. Turning the knob changes that, and the guide adds that sticking strictly to -14 isn't always the best approach."
  - q: "What is the true peak ceiling in Logic Mastering Assistant?"
    a: "Apple says Mastering Assistant limits the processed signal to -1 dBFS true peak. The parameter list in the user guide has no control for changing that ceiling."
  - q: "Why are some Mastering Assistant characters greyed out?"
    a: "Apple's guide says the Transparent, Punch and Valve character presets are only available on Macs with Apple silicon. Clean is the one left on other Macs."
  - q: "Should I normalize when bouncing a mastered song in Logic?"
    a: "Logic's Normalize On setting scans for the highest peak and raises the level so that peak sits at the maximum possible level without clipping. Over a master already limited to -1 dBTP, I'd use Off or Overload Protection Only so the bounce keeps the ceiling Mastering Assistant set."
sources:
  - title: "Logic Pro User Guide for Mac, Mastering Assistant overview"
    url: "https://support.apple.com/guide/logicpro/mastering-assistant-overview-lgcp7f94da0b/mac"
    checked: 2026-12-14
  - title: "Logic Pro User Guide for Mac, Add Mastering Assistant to a project"
    url: "https://support.apple.com/guide/logicpro/add-mastering-assistant-to-a-project-lgcpcdadb295/mac"
    checked: 2026-12-14
  - title: "Logic Pro User Guide for Mac, Mastering Assistant parameters"
    url: "https://support.apple.com/guide/logicpro/mastering-assistant-parameters-lgcpa4b810ba/mac"
    checked: 2026-12-14
  - title: "Logic Pro User Guide for Mac, Loudness Meter"
    url: "https://support.apple.com/guide/logicpro/loudness-meter-lgce12d9d256/mac"
    checked: 2026-12-14
  - title: "Logic Pro User Guide for Mac, Bounce a project to an audio file"
    url: "https://support.apple.com/guide/logicpro/bounce-a-project-to-an-audio-file-lgcp785a41c3/mac"
    checked: 2026-12-14
  - title: "Logic Pro User Guide for Mac, Uncompressed bounce options"
    url: "https://support.apple.com/guide/logicpro/uncompressed-bounce-options-lgcpb7e35135/mac"
    checked: 2026-12-14
  - title: "Spotify for Artists, Loudness normalization on Spotify"
    url: "https://support.spotify.com/uk/artists/article/loudness-normalization/"
    checked: 2026-12-14
draft: false
---

Mastering Assistant has one number baked into it that you can't turn: it limits the processed signal to -1 dBFS true peak. Everything else on the panel moves, including the loudness, and the interesting part is what happens when you move the loudness without thinking about that fixed ceiling.

Apple sells the plug-in in fairly grand terms. Its user guide says Mastering Assistant analyses your audio and fine-tunes it with dynamic adjustments, frequency corrections and "additional sonic enhancements", and that using it will help your project meet "industry-specified loudness levels" for streaming services like Apple Music. That's the marketing paragraph. The parameter page underneath it is more useful, because it tells you what each control is doing and where the defaults sit. Everything below comes from Apple's Logic Pro User Guide for Mac and Spotify's loudness page for artists, read on 14 December 2026.

## Getting it onto the mix

There are two ways in. You can click the Mastering Assistant slot on the stereo output channel strip, or choose Mastering Assistant from the Mix menu. If the slot isn't there, it's been hidden: Logic Pro > Settings > View > Mixer has a checkbox called Show "Mastering Assistant" Button in Stereo Output.

Adding it triggers an analysis straight away. Apple says the plug-in analyses the whole project unless a cycle is set, in which case it only looks at the part inside the cycle area. That detail matters more than it sounds. If you left a four-bar cycle on the chorus from your last mix pass, the analysis is built from the chorus alone, and the EQ curve and width setting it suggests are answers to a question about a few seconds of the song.

So clear the cycle first, unless you deliberately want it tuned to one section. Once you change the mix, the Reanalyze button runs the analysis again, and its label changes to Reanalyze Section when a cycle is set, which is a handy reminder of which question you've asked.

Apple's recommended workflow starts a step earlier than the plug-in: finish the mix, make sure it's balanced and has enough headroom that it doesn't clip, and only then add Mastering Assistant. I'd take that literally. The analysis is only as good as what it's fed, and a mix that's already clipping the output gives it nothing to work with.

## Character: four flavours, one of them for everyone

The Character menu picks the processing chain. Apple describes four:

| Character | Apple's description | Apple silicon only |
|---|---|---|
| Clean | Transparent yet punchy; suggested for EDM, acoustic music | No |
| Valve | Simulated tube chain, deep low end and refined high end; suggested for acoustic and hip-hop | Yes |
| Punch | Aggressive, subtle mid-range emphasis; suggested for rock | Yes |
| Transparent | Modelled on a modern, tight-sounding compressor; suggested for most genres | Yes |

If you're on an Intel Mac, Clean is the whole menu. The genre suggestions and the sound descriptions are Apple's, and I'd treat them as a starting point rather than a rule. Switching character is cheap, so the practical move is to set Loudness Compensation on (more on that below) and flip between them at matched level.

## Auto EQ and Custom EQ

After the analysis, Mastering Assistant draws the correction curve it intends to apply, with the Auto EQ slider at 100 percent. The slider scales that correction. At 50 percent you get half of whatever the analysis decided, which is the most direct way to keep the plug-in's tonal opinion while taking some of the edge off it.

Custom EQ sits on top. Turn it on and you get three broad control points:

- a low shelf, settable from 20 Hz to 200 Hz
- a mid band, from 200 Hz to 8.0 kHz
- a high shelf, from 8.0 kHz to 20.0 kHz

Each has a gain range of plus or minus 6 dB. Apple calls them "very broad-stroke" adjustments, and that's the right way to think about them. If a mix needs more than 6 dB of anything at the mastering stage, the fix belongs back in the mix.

## Loudness, and why centre means -14

Here is the setting that does the most. Apple says that with the Loudness knob at its centre position, the output "typically registers at around -14 LUFS-I", which it notes is the target loudness for many streaming platforms. Then, to its credit, the guide adds that sticking strictly to that value isn't always the best approach, and that the right loudness varies with genre and the project.

That -14 lines up with Spotify. Spotify's artist page says it adjusts tracks to -14 dB LUFS during playback, measured to the ITU 1770 standard. A master at centre goes through Spotify more or less untouched in level. Turn the knob up to land at -10 LUFS, and Spotify turns the track down 4 dB. You've added limiting for loudness the listener on the default setting never hears.

Now the ceiling. Mastering Assistant limits to -1 dBTP whatever the knob says. Spotify's mastering tips ask for true peak below -1 dBTP in general, and below -2 dBTP if your master is louder than -14 LUFS integrated, because louder tracks pick up more distortion when they're encoded.

Put those side by side and the centre position is the only part of the Loudness knob's range that I can say, from Spotify's page, meets Spotify's advice as it stands. Above it, you're louder than -14 with a -1 dBTP ceiling, which is 1 dB hotter than Spotify recommends for that case. The parameter list Apple publishes has no ceiling control. If you want a loud master and Spotify's -2 dBTP, my view is that you either leave the Loudness knob at or below centre, or do your final limiting with something that lets you set the ceiling yourself.

If you're releasing a dynamic track and you're happy near -14, none of this costs you anything. I'd leave it at centre and stop fiddling.

## The meters, and how to get an honest integrated reading

The LUFS meter shows M, S and I: momentary, short-term and integrated loudness of the processed signal. A meter turns yellow when it goes over the target. Next to it is an LU Range field and a Start/Pause button, and the integrated figure only means something if you use that button properly.

Start begins the measurement, Pause holds the last reading, Reset clears it. To measure the whole song, press Reset, press Start, play from the top to the end without skipping, then read I. If you jumped around the arrangement while auditioning, the integrated number is an average of whatever you happened to play.

The True Peak meter reads in dBTP, with the bar turning yellow above -3 dB and red above 0 dB. Clicking it clears the max reading. On the processed signal it shouldn't go above -1, given the limiter, but it's worth checking after a reanalysis.

For a second opinion, Logic's separate Loudness Meter plug-in sits under Metering > Loudness Meter in the Audio Effect menu. Apple says it conforms to EBU R 128, and you can drag its target line anywhere between -30 LUFS and 0 LUFS. Apple also reminds you that one LU equals one decibel, which is what makes the Spotify arithmetic above as simple as subtraction.

## Width and the mono check

The Width knob is left at centre unless the analysis decides your mix is too narrow or too wide, in which case it moves it for you. That's worth noticing: if the knob isn't at centre when you open the plug-in, Mastering Assistant has made a call about your stereo image.

Turn it fully left and you get mono, which Apple suggests using to check mono compatibility. The correlation meter alongside reads from -1 to +1. Apple says your project should sit above 0, that +1 means the channels are completely in phase, and that anything below 0 means out-of-phase material that can cancel when the signal is summed to mono. A quick pass in mono with an eye on that meter is the cheapest check on the panel.

## Two buttons to switch off before you bounce

Bypass flips to the unprocessed audio. Loudness Compensation matches the processed level to the original, so that a comparison isn't won by whichever is louder. Both are good habits while listening, and Apple says both should be turned off before bouncing. Leave Bypass on and your bounce is the unmastered mix. Loudness Compensation exists to pull the processed level back to the original's, which is the opposite of what you want in a master file.

## The bounce setting that can undo the ceiling

The last trap isn't in Mastering Assistant at all. Logic's Bounce dialog has a Normalize pop-up with three options. Off does nothing. Overload Protection Only turns the level down only when it goes above 0 dB. On scans for the highest peak and raises the whole file until that peak sits at the maximum possible level without clipping.

Over a master that Mastering Assistant has just limited to -1 dBTP, raising the peak to the maximum level the file allows gives away the margin you set. In my judgement Off is the right setting for a mastered bounce, and Overload Protection Only is a harmless safety net.

The rest of the dialog is ordinary. For an uncompressed master you choose AIFF, WAVE or CAF, bit depth from 8-bit to 32-bit float, and a sample rate from 11.025 to 192 kHz. Apple recommends dithering when you go from 24-bit to 16-bit. Mastering plug-ins can add noise, and Apple warns that Include Audio Tail shouldn't be ticked when they're in use, or the bounce file runs on far too long. With Mastering Assistant on the output, that warning applies to you.

Before you send the file anywhere, open the bounce dialog and check Normalize is set to Off, then check what the destination wants. Spotify's numbers are in [what Spotify does to your master](/articles/spotify-loudness-normalization-master/), Apple's are in [Apple Digital Masters](/articles/apple-digital-masters-aac-encoding/), and if you haven't bought Logic yet, [subscription or one-time purchase](/articles/logic-pro-creator-studio-or-buy/) covers what each costs.
