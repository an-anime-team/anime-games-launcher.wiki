# Version 1

## v1_visual_get_card_picture(edition)

```rs
fn v1_visual_get_card_picture(edition: &str) -> String;
```

This function should return a URI to the picture for the game card widget in the launcher. For better view it's recommended to use pictures with appropriate resolution. For better performance it's also recommended to use lower quality pictures.

> As a note, launcher right now doesn't accept URLs to the pictures. So you have to implement image downloading to some local folder and return a path to it.

### Example implementation:

```lua
-- Get card picture URI
function v1_visual_get_card_picture(edition)
  local uri = "https://cdn.steamgriddb.com/grid/393b37dd7097776b1b56b10897e1a054.png"
  local path = "/tmp/.genshin-" .. edition .. "-card"

  -- Return cache path if the file is already downloaded
  if io.open(path, "rb") ~= nil then
    return path
  end

  -- Download the file if it's not downloaded yet
  local file = io.open(path, "w+")

  file:write(v1_network_http_get(uri))
  file:close()

  return path
end
```

## v1_visual_get_background_picture(edition)

```rs
fn v1_visual_get_background_picture(edition: &str) -> String;
```

This function should return a URI to the background picture for the game. Launcher doesn't use this picture anywhere right now but it's planned to have some kind of "classic view" in the future.

> As a note, launcher right now doesn't accept URLs to the pictures. So you have to implement image downloading to some local folder and return a path to it.

### Example implementation:

```lua
-- Get background picture URI
function v1_visual_get_background_picture(edition)
  local uri = social_api(edition)["data"]["adv"]["background"]

  local path = "/tmp/.genshin-" .. edition .. "-background"

  if io.open(path, "rb") ~= nil then
    return path
  end

  local file = io.open(path, "w+")

  file:write(v1_network_http_get(uri))
  file:close()

  return path
end
```