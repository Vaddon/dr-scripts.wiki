# get_settings and script args
It's not as easy as calling `get_settings` if the script can take args which represent other YAML files to load or settings to overwrite. For example, see https://github.com/rpherbig/dr-scripts/pull/2239/files#r157391191

# multiple functions with the same name (in common*)
See https://github.com/rpherbig/dr-scripts/pull/2231#issuecomment-352250005

# functions in common* being added or renamed
See https://github.com/rpherbig/dr-scripts/pull/2192#issue-280696904

# missing module reference in common* functions
See https://github.com/rpherbig/dr-scripts/pull/2231/commits/74a463e49beec670e4aa4b15af607b3366d4fd9f

# avoid use of fput (in favor of bput) whenever possible
TODO: Find example