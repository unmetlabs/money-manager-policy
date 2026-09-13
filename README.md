# Money Manager — Privacy Policy

The public privacy policy for **Money Manager** (`com.unmetlabs.moneymanager`) by Unmet Labs,
served by GitHub Pages from this repository's `main` branch.

`index.html` is **generated** — do not edit it here. The source of truth is
`docs/privacy-policy.md` in the Money Manager code repository. To publish a change:

```sh
# in the code repository
python3 tool/build_privacy_policy_html.py        # refuses to build with any <INSERT …> left
cp site/index.html ../money-manager-privacy/index.html

# in this repository
git add index.html
git commit -m "Update privacy policy"
git push
```

Pages redeploys automatically within a minute or two of the push.

Contact: unmetlabs@gmail.com
