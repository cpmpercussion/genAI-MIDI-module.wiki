A config for Arturia MiniLab3 and Analog Lab V. This requires macOS and that macOS's IAC MIDI driver be enabled with at least one bus called "Bus 1".


```
# The configuration file for the GenAI-MIDI-module

title = "MiniLab and Analogue V configuration"

log = true
verbose = true

# Metadata about this configuration
[owner]
name = ""

# Interaction Configuration
[interaction]
mode = "callresponse" # Can be: "callresponse", "polyphony", "battle", "useronly"
threshold = 0.1 # number of seconds before switching in call-response mode
input_thru = false


# Model configuration
[model]
dimension = 9
file = "models/musicMDRNN-dim9-layers2-units64-mixtures5-scale10.h5"
size = "s" # Can be one of: xs, s, m, l, xl
sigmatemp = 0.01
pitemp = 1
timescale = 1

# MIDI Mapping
[midi]
in_device = "Minilab3 MIDI"
out_device = "IAC Driver Bus 1"
input = [
  ["note_on", 1],
  ["control_change", 1, 74], # bright
  ["control_change", 1, 71], # drive
  ["control_change", 1, 76], # time
  ["control_change", 1, 77], # vibrato
  ["control_change", 1, 93], # chorus
  ["control_change", 1, 18], # general
  ["control_change", 1, 19], # general
  ]
output = [
  ["note_on", 1],
  ["control_change", 1, 74], # bright
  ["control_change", 1, 71], # drive
  ["control_change", 1, 76], # time
  ["control_change", 1, 77], # vibrato
  ["control_change", 1, 93], # chorus
  ["control_change", 1, 18], # general
  ["control_change", 1, 19], # general
]

# Websocket section enables websocket sending, remove to disable websocket sending
[websocket]
client_ip = "192.168.0.103" # The address to send messages to
client_port = "3000" # The port to send messages to
server_ip = "localhost" # The address of this server
server_port = "5001" # The port this server should listen on.
```