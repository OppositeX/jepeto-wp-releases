# jepeto-wp-releases

Public release-proxy for **OppositeX/jepeto-wp**.

This repo holds nothing but tagged releases — the actual plugin source lives privately
in the companion repo. Each tag here mirrors a tag from the private source repo, with
the built plugin zip attached as a release asset.

Plugin-Update-Checker on every install of the plugin reads update metadata + downloads
the zip from this repo anonymously. No tokens needed in the plugin source. Tag-mirroring
is automated by the private repo's GitHub Action via a Contents:Write PAT held only as
an Actions secret on the private repo (`RELEASES_PAT`).
