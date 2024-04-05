1. Install **Speech Dispatcher**
2. Install **RHVoice** and voices for it
3. Copy the _speech-dispatcher_ directory to _$HOME/.config_
4. There, edit _speechd.conf_, where uncomment the line with `AddModule "rhVoice"` and add the line:
`DefaultModule rhvoice`
5. To avoid crackles when run other audio software (such as Reaper or Ardour), if you use Pipewire or Pulse, uncomment `AudioOutputMethod "pulse"`