ℹ️ this documentation is superseded by https://github.com/tagbase/tagbase-server/blob/main/wiki/Release-Management.md

# Release HOWTO

The following document should be followed for anyone wishing to release tagbase-server. The guide provides a example release for tagbase-server **v0.3.0**. We therefore use the following variables

_old.version_ == **v0.7.0**
_release.version_ == **v0.8.0**

# Update release version

Change _old.version_ to _release.version_ as follows (works on macOS using `zsh`)

```
grep -ilr 'v0.7.0' * | xargs -I@ sed -i '' 's/v0.7.0/v0.8.0/g' @
```

Commit your changes to `main` branch.

# Create a Tag for the Release

Create a tag with the following command (change the actual `release.version`)

```
git tag -a <release.version> -m "Tag tagbase-server <release.version>"
```

Push the tag to remote upstream canonical Github server

```
git push --tags
```

# Create Github release

* Navigate to [tagbase-server/tags](https://github.com/tagbase/tagbase-server/tags) and (on the right hand side) _create release_.
* On the next page name the release after the `<release.version>`.
* Then _Auto-generate release notes_ using the button with the same name. This will grab all the activity for the given tag and generate a clean release report. An example can be found [here](https://github.com/tagbase/tagbase-server/releases/tag/v0.3.0).
* Scroll down and **Publish release**.

# Conclusion

If all went well, you've successfully released tagbase-server... congratulations 🎉 🥳 🎉 .

If you have any issues please [open an issue](https://github.com/tagbase/tagbase-server/issues) and tag it with **release**.