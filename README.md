# Mathys.contact
Personal branding website

The site is the personal branding prototype.

## Deploy

Every push to `main` uploads the site to Infomaniak over FTP on port 21. The workflow can also be started from the Actions tab. The configured host rejected explicit FTPS (`500 This security scheme is not implemented`), so the upload uses FTP.

Create these repository secrets in Settings → Secrets and variables → Actions. Do not commit the values.

| Secret | Required | Value |
| --- | --- | --- |
| `FTP_SERVER` | yes | FTP hostname, usually `ftp.infomaniak.com` |
| `FTP_USERNAME` | yes | FTP username |
| `FTP_PASSWORD` | yes | FTP password |
| `FTP_SERVER_DIR` | no | Remote directory. Defaults to `/` (web root). A trailing `/` is added if missing. |

The upload includes `index.html` and other site files. It skips `.git`, `.github`, and this README.
