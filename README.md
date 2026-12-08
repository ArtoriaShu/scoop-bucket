# ArtoriaShu Scoop bucket

Install the self-contained x64 portable build of ParcelZip on Windows 10 or 11.

```powershell
scoop bucket add artoriashu https://github.com/ArtoriaShu/scoop-bucket
scoop install artoriashu/parcelzip
```

```powershell
scoop update
scoop update artoriashu/parcelzip
```

## Updating ParcelZip

The [manifest](bucket/parcelzip.json) points to the portable ZIP in the ParcelZip release. Scoop's [manifest updater](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifest-Autoupdate) can refresh the version, URL, and SHA-256 from a published release.
