This is a non-exhaustive list of preferences available in the port. You can set these values with the `/p` text commmand, or you can edit `prefs.json` in your user directory. To find this file see the preamble of [[Configuring your Controls]].

 Key | Type | Default | Description 
---|---|---|---
`hullColor` | CSS Color Hex | `#fefefe` | Use these to set custom hull colors used on your player character in FFA games
`hullTrimColor` | | `#2b2b2b` | 
`cockpitColor` |  | `#0333ff` |
`gunColor` | | `#333` | 
`ignoreCustomColors` | boolean | false | Ignore other players' custom colors
`ignoreCustomGoodySound` | boolean | false | Always use the default goody pickup sound (don't allow level sets to override it)
`ignoreLevelCustomColors` | boolean | false | Never use level script's player colors
`defaultArgs` | string | "" | you can use this to set arguments that will be parsed every time the game runs.
`fullscreen` | boolean | false | run the game in fullscreen mode - requires restart
`fov` | integer | 50 | Set field of view in degrees
`fxaa` | boolean | true | enable fxaa antialiasing
`dither` | boolean | true | enable anti-color-band dithering
`showSpecular` | boolean | true | enable specular lighting
`useLegacyRenderer` | boolean | false | use a renderer for older hardware that does not require FBOs
`showElo` | boolean | false | show player ratings at all times


