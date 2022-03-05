# Release HOWTO

The following document should be followed for anyone wishing to release tagbase-server. The guide provides a example release for tagbase-server **v0.3.0**. We therefore use the following variables

_old.version_ == **v0.2.0**
_release.version_ == **v0.3.0**

## Update release version

Change _old.version_ to _release.version_ in the following files.

* [README.md](https://github.com/tagbase/tagbase-server/blob/main/README.md)
* [openapi.yaml](https://github.com/tagbase/tagbase-server/blob/main/openapi.yaml)
* [tagbase_server/tagbase_server/openapi/openapi.yaml](https://github.com/tagbase/tagbase-server/blob/main/tagbase_server/tagbase_server/openapi/openapi.yaml)

Commit your changes to `main` branch.

## Create a Tag for the Release
Create a tag with the following command (change the actual `release.version`)

```git tag -a <release.version> -m "Tag tagbase-server <release.version>"```

Push the tag to remote upstream canonical Github server

```git push --tags```

# Conclusion

If all went well, you've successfully released tagbase-server. If you have any issues please [open an issue](https://github.com/tagbase/tagbase-server/issues) and tag it with **release**.