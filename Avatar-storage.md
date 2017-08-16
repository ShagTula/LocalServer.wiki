# Avatar storage
Avatar storage service provides small storage for avatar images. Avatar is `png` image with `64x64` resolution. Avatar storage API located at `/avatar/`. Null avatar is `/avatar/none.png`.
# Api
## Load image (`/avatar/load?name=string`)
Loading or updating images require OAuth2 key with public access level. Request must contains entity, representing png file.
### Response codes
| Code | Description | Return |
|:-:|:-:|:-:|
| 201 | Ok, new avatar created | None |
| 202 | Ok, image loaded | None |
| 400 | Invalid request(doesn't have entity, can't parse image or name already exists) | None |
| 401 | Require authentication | None | 
| 422 | Image resolution is more or less than 64x64 | None |
| 417 | Prohibited content detected! Ban for 1 hour and report this | Cause |

## Get image (`/avatar/name.png`, where `name` is image name)
Return `200` and image on success, `404` if avatar not found. All messages are accessible directly from internet without any access token!