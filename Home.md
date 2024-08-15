
## Release Streams
_Currently there are two actively maintained release streams._

### release/connector-v0.4.x
* main product branch

```
# change version in Cargo.tom
git co release/connector-v0.4.x && git merge --ff-only main
# adjust version in Cargo.toml
git tag connector-v0.4.zzz
git push origin release/connector-v0.4.x --tags
```


### release/connector-v0.3.x
* older version kept for potential users
* receives only maintenance patches
