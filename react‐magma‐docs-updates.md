We have a lot of exciting work planned for our docs site, and it'll need to happen in a very specific order:

1. Update component hierarchy ([#735](https://github.com/cengage/react-magma/issues/735))
   * We need to do this first in order for indexing and search to work as expected

2. Add a way to toggle between Magma versions on docs site ([#1512](https://github.com/cengage/react-magma/issues/1512))

3. Delete landing page and redirect `https://react-magma.cengage.com/` to `https://react-magma.cengage.com/version/latest/` ([#872](https://github.com/cengage/react-magma/issues/872))
   * Note: this is tricky right now because we have 2 versions (and plan to continue to support 2 versions). `latest` is the last released and we may need to force it to be latest of version 4 (or 5 once we have it)

4. Figure out if we can change our versioning urls from `https://react-magma.cengage.com/version/4.6.0/api/alert/` to `https://4-6-0.react-magma.cengage.com/alert` 
   * This would improve indexing for search
   * As a side note, when netlify does a release, they do publish pages like this `https://4-6-0--upbeat-sinoussi-f675aa.netlify.app`. If we can't achieve the ideal solution above, would this be helpful?

5. Improve Google Indexing and add sitemap XML ([#921](https://github.com/cengage/react-magma/issues/921))

6. Implement Search using Algolia and ask Algolia support to re-index our site ([#325](https://github.com/cengage/react-magma/issues/325))

7. Upgrade Gatsby version ([#1022](https://github.com/cengage/react-magma/issues/1022))