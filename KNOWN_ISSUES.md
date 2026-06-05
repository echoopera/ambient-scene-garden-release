# Known Issues

## Ableton Extensions Beta

ASG is built on the Ableton Extensions SDK beta. Behavior may vary across Live builds with different Extensions support.

## MIDI Only

ASG currently runs from MIDI clips. Audio clip support is not part of this MVP.

## Expressive Chords Requires Chord Print

When a MIDI effect generates chords from trigger notes, the source clip may not contain the actual chord notes. ASG can detect likely chord-generating devices, but it cannot directly read post-MIDI-effect output from the original clip.

Use the Chord Print workflow when prompted.

## Track Placement Needs Testing

ASG tries to use or clone useful instrument tracks so generated MIDI lands somewhere playable. Testers should check whether clips land where expected in their Live Set.

## Save / Recall Not Included

This MVP does not yet include a library for saving, recalling, tagging, or favoriting generated Gardens.

## Arrangement Intelligence Not Included

ASG currently creates structured musical possibilities. It does not yet generate a complete timeline arrangement or launch sequence.

## No Telemetry

ASG does not collect automatic tester analytics. Feedback must be reported manually.

## Product Page

https://echoopera.com/ASG/
