# Investigation - 5moukehd2
## Raw Proof & Explanation

The files inside ValkyrieLogs contain the raw data which led us to the conclusion that 5moukehd2 is spoofing his device from PC to console. Most of the information in the JSON files is irrelevant, except for the InferredPlatform and InputCapabilitiesMask. We collect the data collected in these json files for everyone, and it is how our Valkyrie system functions.

`9vnot examplar console join.json` - This is the "examplar" client data for a genuine console user, taken from 9vnot on the 26th of December at 10:17PM. 9vnot is not involved in these investigations, we merely used this data to show what a console user SHOULD display. Note that InputCapabilitiesMask = 124, and InferredPlatform = "Console".

`smouke December 26th 2031 join.json` - This is the log that was used to convict him of spoofing, taken at 8:31 on December 26th 2026. As clearly shown, InputCapabilitiesMask = 6, and InferredPlatform = "Desktop". This lines up with what is seen in `smouke December 21 join.json`, and is consistent across the many many many other logs which i cannot be bothered to upload, so it isnt just a one off or coincidence, or the system failing. he is a PC player.

`smouke December 21 join.png` - This is proof of him in game, at the same time on December 26th 2026, spoofing our leaderboard to show on console. As you all know, our device detector doesnt simply pick up if a controller is in use. if a controller were in use and he was on PC while not  attempting to spoof, there would be a warning sign next to a desktop. Therefore, we have to conclude that the fact he is showing console despite being on PC means he is intentionally spoofing his device on the leaderboard.

If you have any questions about this, ask @chookitate