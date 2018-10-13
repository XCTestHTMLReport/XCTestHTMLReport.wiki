## Steps

Here are the steps to follow to release a new version:

- Make sure all the PRs are merged to `develop`
- Bump the version on the `develop` branch
- Create a PR from `develop` to `master`
- Merge
- Build the `xchtmlreport` binary
- Zip the `xchtmlreport`
- Create a new release on GitHub
- Add `xchtmlreport.zip` to the release and append the version number xchtmlreport-1.6.1.zip
- Close all the tickets that were released
- Update the download link and the SHA256 `xchtmlreport.rb` on `master`
- Update the version in `install.sh`

## How to get the SHA256

```
$ curl -L "https://github.com/TitouanVanBelle/XCTestHTMLReport/archive/1.6.1.tar.gz" -o 1.6.1.tar.gz"
$ shasum -a 256 1.6.1.tar.gz
```