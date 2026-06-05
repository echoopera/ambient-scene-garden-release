# Privacy And Security

Product page: https://echoopera.com/ASG/

## Short Version

Ambient Scene Garden runs locally inside Ableton Live through the Ableton Extensions runtime. It does not send MIDI notes, clip names, track names, device names, or project data to any external service.

## What ASG Reads

ASG reads:

- the selected MIDI clip notes
- basic clip metadata such as duration and note count
- Live Set scale context where available
- selected track MIDI device information used for chord-generator detection

## What ASG Writes

After the user clicks `Create Garden`, ASG may create:

- Ableton scenes
- MIDI tracks or cloned/useful target tracks
- MIDI clips
- generated MIDI note data

ASG modifies the current Live Set only after user confirmation.

## What ASG Does Not Do

ASG does not:

- call external network services
- upload project data
- collect analytics
- write files to disk at runtime
- use browser local storage
- use shell commands
- include API keys or credentials in the package

## Package Contents

The release `.ablx` contains only:

- `manifest.json`
- `dist/extension.js`

It does not include:

- `.env`
- source maps
- `node_modules`
- vendor SDK packages
- planning docs
- local machine paths

## Logging

ASG debug logging is disabled in this tester package.

With debug logging disabled, ASG does not print source clip names, source track names, source device names, MIDI note manifests, or full device snapshots.

## Security Review

This release was checked for:

- personal local paths
- external AI/developer-tooling references in the packaged runtime
- API key and credential patterns
- runtime network calls
- runtime filesystem writes
- shell execution
- browser storage usage
- unsafe dynamic execution

No packaged runtime issues were found during this pass.

## Residual Risk

Ableton Extensions are currently beta. Host behavior may change across Live versions, so this MVP should be treated as a controlled tester release.
