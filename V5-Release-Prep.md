  # V4 → V5 Parity — All Changes Since V5 Branch

  All `v4/dev` commits merged after the **2025-10-03 V4→V5 sync** (`f53f7750`, #1952) — the point V5 last absorbed V4 in bulk. Everything before that date is already shared. Each row verified by content diff against
  `dev` (V5).

  **Legend:** ❌ missing · ⚠️  partially in V5 · 🔧 build/CI/release infra (V5 manages separately) · ✅ already in V5
  **Totals:** ❌ 4 · ⚠️  5 · 🔧 22 · ✅ 136 — **167 changes**

  | St | V4 PR | V5 PR | Component | Change |
  |---|---|---|---|---|
  | ❌ | [#2126](https://github.com/cengage/react-magma/pull/2126) | — | Alert | Fix SyntaxError in `dismissible` docs section |
  | ❌ | [#2273](https://github.com/cengage/react-magma/pull/2273) | — | Docs | Fix broken doc examples (multi) |
  | ❌ | [#2362](https://github.com/cengage/react-magma/pull/2362) | — | Dropzone | Fix docs example |
  | ❌ | [#2464](https://github.com/cengage/react-magma/pull/2464) | — | Charts | Add focus support for inner chart content |
  | ⚠️  | [#2248](https://github.com/cengage/react-magma/pull/2248) | partial | Docs | Fix TypeScript issues in docs |
  | ⚠️  | [#2253](https://github.com/cengage/react-magma/pull/2253) | partial | AIButton | Fix Sandbox examples |
  | ⚠️  | [#2346](https://github.com/cengage/react-magma/pull/2346) | [#2437](https://github.com/cengage/react-magma/pull/2437) | Modal / CharCounter | Fix Safari-specific focus & rendering |
  | ⚠️  | [#2358](https://github.com/cengage/react-magma/pull/2358) | [#2295](https://github.com/cengage/react-magma/pull/2295) | NativeSelect | Enhance a11y for error states / aria attrs |
  | ⚠️  | [#2475](https://github.com/cengage/react-magma/pull/2475) | — | TreeView / Checkbox | Stop "All subitems selected" announcement |
  | 🔧 | [#1954](https://github.com/cengage/react-magma/pull/1954) | — | Build | Replace GATSBY_EMPTY_ALT with empty alt for images |
  | 🔧 | [#1962](https://github.com/cengage/react-magma/pull/1962) | — | Docs | Date Picker internalization (4.10.0) |
  | 🔧 | [#1968](https://github.com/cengage/react-magma/pull/1968) | — | Build | Revert "Replace GATSBY_EMPTY_ALT…" |
  | 🔧 | [#1972](https://github.com/cengage/react-magma/pull/1972) | — | Charts | Migrate from microbundle to Rollup |
  | 🔧 | [#1989](https://github.com/cengage/react-magma/pull/1989) | — | CI | Match workflows with dev and main |
  | 🔧 | [#2165](https://github.com/cengage/react-magma/pull/2165) | — | Build | Delete extra `.changeset` folder |
  | 🔧 | [#2224](https://github.com/cengage/react-magma/pull/2224) | — | Charts | Update changeset name |
  | 🔧 | [#2255](https://github.com/cengage/react-magma/pull/2255) | — | Docs | Add mdx tscheck script |
  | 🔧 | [#2280](https://github.com/cengage/react-magma/pull/2280) | — | CI | Add support for trusted publishers |
  | 🔧 | [#2284](https://github.com/cengage/react-magma/pull/2284) | — | CI | Add support for trusted publishers (2) |
  | 🔧 | [#2286](https://github.com/cengage/react-magma/pull/2286) | — | CI | Add support for trusted publishers (3) |
  | 🔧 | [#2288](https://github.com/cengage/react-magma/pull/2288) | — | Deps | Upgrade polished to 3.7.2 |
  | 🔧 | [#2290](https://github.com/cengage/react-magma/pull/2290) | — | CI | Update github workflows |
  | 🔧 | [#2297](https://github.com/cengage/react-magma/pull/2297) | — | CI | One workflow for all publishing and preview |
  | 🔧 | [#2300](https://github.com/cengage/react-magma/pull/2300) | — | CI | npm trusted publisher |
  | 🔧 | [#2354](https://github.com/cengage/react-magma/pull/2354) | — | Build | Clean up changelogs |
  | 🔧 | [#2364](https://github.com/cengage/react-magma/pull/2364) | — | Build | Sync main 4.12 (v4-internal) |
  | 🔧 | [#2477](https://github.com/cengage/react-magma/pull/2477) | — | CI | Add snyk security scanning |
  | 🔧 | — | — | Publish | Force version bump for stuck prerelease versions |
  | 🔧 | — | — | Publish | Add repository.url for npm provenance |
  | 🔧 | — | — | Release | Update landing for 2.6.1 |
  | 🔧 | — | — | Release | Update landing for 2.6.1 (again) |
  | ✅ | [#1967](https://github.com/cengage/react-magma/pull/1967) | [#1970](https://github.com/cengage/react-magma/pull/1970) | DatePicker | Fix issue with canvas (jsdom error) |
  | ✅ | [#1978](https://github.com/cengage/react-magma/pull/1978) | [#1988](https://github.com/cengage/react-magma/pull/1988) | Modal | Add new `headerLevel` prop |
  | ✅ | [#1986](https://github.com/cengage/react-magma/pull/1986) | [#1990](https://github.com/cengage/react-magma/pull/1990) | DatePicker | Add new keyboard control |
  | ✅ | [#2013](https://github.com/cengage/react-magma/pull/2013) | [#2007](https://github.com/cengage/react-magma/pull/2007) | Modal & Drawer | Content behind Drawer is scrollable |
  | ✅ | [#2014](https://github.com/cengage/react-magma/pull/2014) | [#2010](https://github.com/cengage/react-magma/pull/2010) | Modal & Drawer | Add `aria-haspopup="dialog"` for trigger buttons |
  | ✅ | [#2016](https://github.com/cengage/react-magma/pull/2016) | [#2003](https://github.com/cengage/react-magma/pull/2003) | Combobox | NVDA does not identify combo-boxes in browse mode |
  | ✅ | [#2019](https://github.com/cengage/react-magma/pull/2019) | [#1992](https://github.com/cengage/react-magma/pull/1992) | TimePicker | Update styles |
  | ✅ | [#2026](https://github.com/cengage/react-magma/pull/2026) | [#1987](https://github.com/cengage/react-magma/pull/1987) | DateTimePicker | Add timezone |
  | ✅ | [#2028](https://github.com/cengage/react-magma/pull/2028) | [#2008](https://github.com/cengage/react-magma/pull/2008) | ToggleButton | Transform issue |
  | ✅ | [#2029](https://github.com/cengage/react-magma/pull/2029) | [#1993](https://github.com/cengage/react-magma/pull/1993) | Checkbox | Add new `ariaLabel` prop |
  | ✅ | [#2030](https://github.com/cengage/react-magma/pull/2030) | [#1991](https://github.com/cengage/react-magma/pull/1991) | AIButton | Fix box-shadow |
  | ✅ | [#2033](https://github.com/cengage/react-magma/pull/2033) | [#1994](https://github.com/cengage/react-magma/pull/1994) | SplitDropdown | Add new `leadingIcon` prop |
  | ✅ | [#2034](https://github.com/cengage/react-magma/pull/2034) | [#1995](https://github.com/cengage/react-magma/pull/1995) | Table | Change logic for `tabIndex` |
  | ✅ | [#2042](https://github.com/cengage/react-magma/pull/2042) | [#2012](https://github.com/cengage/react-magma/pull/2012) | Icons | Update react-magma-icons to 3.2.2 |
  | ✅ | [#2043](https://github.com/cengage/react-magma/pull/2043) | [#1996](https://github.com/cengage/react-magma/pull/1996) | Select | Add cyclical navigation across options |
  | ✅ | [#2044](https://github.com/cengage/react-magma/pull/2044) | [#2035](https://github.com/cengage/react-magma/pull/2035) | Select & MultiSelect | Add `ariaLabel` prop |
  | ✅ | [#2045](https://github.com/cengage/react-magma/pull/2045) | [#2011](https://github.com/cengage/react-magma/pull/2011) | Accordion | Fix accessibility render issue |
  | ✅ | [#2047](https://github.com/cengage/react-magma/pull/2047) | [#2032](https://github.com/cengage/react-magma/pull/2032) | Select | Fix scrollbar issue |
  | ✅ | [#2048](https://github.com/cengage/react-magma/pull/2048) | [#2036](https://github.com/cengage/react-magma/pull/2036) | Docs | Miscellaneous fixes (NavTabs, Tabs, Toast) |
  | ✅ | [#2054](https://github.com/cengage/react-magma/pull/2054) | [#2049](https://github.com/cengage/react-magma/pull/2049) | NavTabs | Fix obscured content when element is focused |
  | ✅ | [#2059](https://github.com/cengage/react-magma/pull/2059) | [#2050](https://github.com/cengage/react-magma/pull/2050) | Dropdown | Add aria controls for dropdown trigger button |
  | ✅ | [#2060](https://github.com/cengage/react-magma/pull/2060) | [#2031](https://github.com/cengage/react-magma/pull/2031) | ButtonGroup | A11y: `ButtonGroup` is list in DOM with `role="list"` |
  | ✅ | [#1966](https://github.com/cengage/react-magma/pull/1966) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | Performance refactor |
  | ✅ | [#2096](https://github.com/cengage/react-magma/pull/2096) | [#2053](https://github.com/cengage/react-magma/pull/2053) | Alert | Add `dismissibleButtonRef` prop |
  | ✅ | [#2113](https://github.com/cengage/react-magma/pull/2113) | [#2063](https://github.com/cengage/react-magma/pull/2063) | NavTabs | Add `aria-labelledby` for multi-instance docs |
  | ✅ | [#2114](https://github.com/cengage/react-magma/pull/2114) | [#2062](https://github.com/cengage/react-magma/pull/2062) | Dropdown | Add aria attributes to improve accessibility |
  | ✅ | [#2116](https://github.com/cengage/react-magma/pull/2116) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | itemSize for virtualized items |
  | ✅ | [#2119](https://github.com/cengage/react-magma/pull/2119) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | Fix virtualization styles |
  | ✅ | [#2120](https://github.com/cengage/react-magma/pull/2120) | [#2357](https://github.com/cengage/react-magma/pull/2357) | Build | Fix build |
  | ✅ | [#2121](https://github.com/cengage/react-magma/pull/2121) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | height prop for virtualization |
  | ✅ | [#2122](https://github.com/cengage/react-magma/pull/2122) | [#2122](https://github.com/cengage/react-magma/pull/2122) | Dropdown | Fix bug with focus behaviour |
  | ✅ | [#2124](https://github.com/cengage/react-magma/pull/2124) | [#2232](https://github.com/cengage/react-magma/pull/2232) | TreeView | Update storybook example |
  | ✅ | [#2128](https://github.com/cengage/react-magma/pull/2128) | [#2090](https://github.com/cengage/react-magma/pull/2090) | Accordion | Fix not-announced Expand/Collapse All button |
  | ✅ | [#2130](https://github.com/cengage/react-magma/pull/2130) | [#2115](https://github.com/cengage/react-magma/pull/2115) | Drawer | Fix scrolling with overflowing content |
  | ✅ | [#2131](https://github.com/cengage/react-magma/pull/2131) | [#2151](https://github.com/cengage/react-magma/pull/2151) | Banner | Docs accessibility |
  | ✅ | [#2134](https://github.com/cengage/react-magma/pull/2134) | [#2129](https://github.com/cengage/react-magma/pull/2129) | Tag | Add aria-label attribute |
  | ✅ | [#2135](https://github.com/cengage/react-magma/pull/2135) | [#2172](https://github.com/cengage/react-magma/pull/2172) | TablePagination | Hide visible label from screen readers |
  | ✅ | [#2143](https://github.com/cengage/react-magma/pull/2143) | [#2127](https://github.com/cengage/react-magma/pull/2127) | TextArea | Fix aria-describedby for helper text |
  | ✅ | [#2144](https://github.com/cengage/react-magma/pull/2144) | [#2055](https://github.com/cengage/react-magma/pull/2055) | Select/Combobox | Fix navigation through disabled items |
  | ✅ | [#2146](https://github.com/cengage/react-magma/pull/2146) | [#2138](https://github.com/cengage/react-magma/pull/2138) | RadioButton | Label not announced with helper/error message |
  | ✅ | [#2160](https://github.com/cengage/react-magma/pull/2160) | [#2150](https://github.com/cengage/react-magma/pull/2150) | Alert | Add margin right |
  | ✅ | [#2161](https://github.com/cengage/react-magma/pull/2161) | [#2151](https://github.com/cengage/react-magma/pull/2151) | Banner | Add role and aria-label attributes |
  | ✅ | [#2164](https://github.com/cengage/react-magma/pull/2164) | [#2139](https://github.com/cengage/react-magma/pull/2139) | Icons | Update react-magma-icons to 3.2.4 |
  | ✅ | [#2170](https://github.com/cengage/react-magma/pull/2170) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | Fix hover/focus styles |
  | ✅ | [#2171](https://github.com/cengage/react-magma/pull/2171) | [#2168](https://github.com/cengage/react-magma/pull/2168) | Banner | Small fix for docs |
  | ✅ | [#2175](https://github.com/cengage/react-magma/pull/2175) | [#2174](https://github.com/cengage/react-magma/pull/2174) | TreeView | Fix treeitem content visibility |
  | ✅ | [#2176](https://github.com/cengage/react-magma/pull/2176) | [#2148](https://github.com/cengage/react-magma/pull/2148) | ToggleButtonGroup | Fix broken css styles |
  | ✅ | [#2178](https://github.com/cengage/react-magma/pull/2178) | [#2167](https://github.com/cengage/react-magma/pull/2167) | Pagination | Add `aria-hidden=true` for ellipsis |
  | ✅ | [#2179](https://github.com/cengage/react-magma/pull/2179) | [#2037](https://github.com/cengage/react-magma/pull/2037) | Pagination | Add announcement when selected page updates |
  | ✅ | [#2182](https://github.com/cengage/react-magma/pull/2182) | [#2147](https://github.com/cengage/react-magma/pull/2147) | DatePicker | Auto-focus today/min date on open |
  | ✅ | [#2183](https://github.com/cengage/react-magma/pull/2183) | [#2152](https://github.com/cengage/react-magma/pull/2152) | Modal & Drawer | Fix focus order for header and close button |
  | ✅ | [#2184](https://github.com/cengage/react-magma/pull/2184) | [#2173](https://github.com/cengage/react-magma/pull/2173) | Docs | Update error message for phone/password input |
  | ✅ | [#2186](https://github.com/cengage/react-magma/pull/2186) | [#2177](https://github.com/cengage/react-magma/pull/2177) | DatePicker | Add focus after clearing date |
  | ✅ | [#2187](https://github.com/cengage/react-magma/pull/2187) | [#2157](https://github.com/cengage/react-magma/pull/2157) | TimePicker | Fix doc accessibility issues |
  | ✅ | [#2188](https://github.com/cengage/react-magma/pull/2188) | [#2185](https://github.com/cengage/react-magma/pull/2185) | Select | Add aria-disabled to disabled select elements |
  | ✅ | [#2189](https://github.com/cengage/react-magma/pull/2189) | [#2162](https://github.com/cengage/react-magma/pull/2162) | Tooltip | Keep tooltip content visible on hover |
  | ✅ | [#2190](https://github.com/cengage/react-magma/pull/2190) | [#2156](https://github.com/cengage/react-magma/pull/2156) | Dropdown | Add `role=menu` for DropdownMenuNavItem children |
  | ✅ | [#2191](https://github.com/cengage/react-magma/pull/2191) | [#2046](https://github.com/cengage/react-magma/pull/2046) | Datagrid | Sort Rows button marked-up as column header |
  | ✅ | [#2192](https://github.com/cengage/react-magma/pull/2192) | n/a | DateTimePicker | Delete redundant story |
  | ✅ | [#2194](https://github.com/cengage/react-magma/pull/2194) | [#2241](https://github.com/cengage/react-magma/pull/2241) | Table/Datagrid | Improve SR announcements for table nav/pagination |
  | ✅ | [#2196](https://github.com/cengage/react-magma/pull/2196) | [#2153](https://github.com/cengage/react-magma/pull/2153) | Multi | Fix accessibility issues in docs |
  | ✅ | [#2205](https://github.com/cengage/react-magma/pull/2205) | [#2204](https://github.com/cengage/react-magma/pull/2204) | DatePicker | Add leading zero for year; fix updating values |
  | ✅ | [#2209](https://github.com/cengage/react-magma/pull/2209) | [#2340](https://github.com/cengage/react-magma/pull/2340) | Select | Select focus border |
  | ✅ | [#2215](https://github.com/cengage/react-magma/pull/2215) | [#2225](https://github.com/cengage/react-magma/pull/2225) | Charts | Fix magma styles on carbon charts |
  | ✅ | [#2216](https://github.com/cengage/react-magma/pull/2216) | [#2213](https://github.com/cengage/react-magma/pull/2213) | Select | Expanded/collapsed state announce |
  | ✅ | [#2221](https://github.com/cengage/react-magma/pull/2221) | [#2207](https://github.com/cengage/react-magma/pull/2207) | Breadcrumb | Fix bug when last item was link and had focus |
  | ✅ | [#2222](https://github.com/cengage/react-magma/pull/2222) | [#2208](https://github.com/cengage/react-magma/pull/2208) | Combobox | Fix issue when NVDA doesn't read placeholder |
  | ✅ | [#2228](https://github.com/cengage/react-magma/pull/2228) | [#2227](https://github.com/cengage/react-magma/pull/2227) | DatePicker | Update aria-label for calendar; announce tooltip |
  | ✅ | [#2229](https://github.com/cengage/react-magma/pull/2229) | [#2223](https://github.com/cengage/react-magma/pull/2223) | Popover | Add `isFullWidth` prop |
  | ✅ | [#2230](https://github.com/cengage/react-magma/pull/2230) | [#2226](https://github.com/cengage/react-magma/pull/2226) | TreeView | Create `selectParents` prop |
  | ✅ | [#2234](https://github.com/cengage/react-magma/pull/2234) | [#2232](https://github.com/cengage/react-magma/pull/2232) | TreeView | Update storybook example |
  | ✅ | [#2237](https://github.com/cengage/react-magma/pull/2237) | [#2233](https://github.com/cengage/react-magma/pull/2233) | DatePicker | Fix "cannot read properties of undefined (focus)" |
  | ✅ | [#2249](https://github.com/cengage/react-magma/pull/2249) | [#2250](https://github.com/cengage/react-magma/pull/2250) | Dropdown | Fix escape issue |
  | ✅ | [#2256](https://github.com/cengage/react-magma/pull/2256) | n/a | ButtonGroup | Revert buttongroup list (superseded by [#2490](https://github.com/cengage/react-magma/pull/2490)) |
  | ✅ | [#2262](https://github.com/cengage/react-magma/pull/2262) | [#2262](https://github.com/cengage/react-magma/pull/2262) | Charts | Revert "add optional `ariaLabel` for SVG container" |
  | ✅ | [#2268](https://github.com/cengage/react-magma/pull/2268) | [#2262](https://github.com/cengage/react-magma/pull/2262) | Charts | Add optional `ariaLabel` for SVG container |
  | ✅ | [#2271](https://github.com/cengage/react-magma/pull/2271) | [#2267](https://github.com/cengage/react-magma/pull/2267) | Pagination | Update aria label |
  | ✅ | [#2272](https://github.com/cengage/react-magma/pull/2272) | [#2269](https://github.com/cengage/react-magma/pull/2269) | TextArea | Change `aria-labelledby` to `aria-describedby` |
  | ✅ | [#2292](https://github.com/cengage/react-magma/pull/2292) | [#2283](https://github.com/cengage/react-magma/pull/2283) | Docs | Update doc examples (Tag, Button, Combobox, …) |
  | ✅ | [#2308](https://github.com/cengage/react-magma/pull/2308) | [#2308](https://github.com/cengage/react-magma/pull/2308) | Charts | Trap focus in Carbon Charts "Show as table" modal |
  | ✅ | [#2309](https://github.com/cengage/react-magma/pull/2309) | [#2289](https://github.com/cengage/react-magma/pull/2289) | Hyperlink | Add new `opensInNewTab` prop |
  | ✅ | [#2310](https://github.com/cengage/react-magma/pull/2310) | [#2295](https://github.com/cengage/react-magma/pull/2295) | NativeSelect | a11y additional content issue |
  | ✅ | [#2311](https://github.com/cengage/react-magma/pull/2311) | [#2265](https://github.com/cengage/react-magma/pull/2265) | Select & Combobox | Announce input changes after clearing value |
  | ✅ | [#2312](https://github.com/cengage/react-magma/pull/2312) | [#2302](https://github.com/cengage/react-magma/pull/2302) | Combobox | Revoke navigation across disabled items |
  | ✅ | [#2315](https://github.com/cengage/react-magma/pull/2315) | [#2301](https://github.com/cengage/react-magma/pull/2301) | Search, Input | Add `role="img"` for SearchIcon; fix Form docs |
  | ✅ | [#2316](https://github.com/cengage/react-magma/pull/2316) | [#2305](https://github.com/cengage/react-magma/pull/2305) | ButtonGroup | Revert reverted button group list PR |
  | ✅ | [#2317](https://github.com/cengage/react-magma/pull/2317) | [#2285](https://github.com/cengage/react-magma/pull/2285) | EmptyState | Add EmptyState component |
  | ✅ | [#2318](https://github.com/cengage/react-magma/pull/2318) | [#2275](https://github.com/cengage/react-magma/pull/2275) | CharCounter/Input/TextArea | Update announce error message |
  | ✅ | [#2320](https://github.com/cengage/react-magma/pull/2320) | [#2294](https://github.com/cengage/react-magma/pull/2294) | Dropdown | Fix update state during filtering |
  | ✅ | [#2322](https://github.com/cengage/react-magma/pull/2322) | [#2282](https://github.com/cengage/react-magma/pull/2282) | Checkbox | Remove `aria-checked` |
  | ✅ | [#2324](https://github.com/cengage/react-magma/pull/2324) | [#2291](https://github.com/cengage/react-magma/pull/2291) | Combobox | Fix focused item not scrolled into view |
  | ✅ | [#2326](https://github.com/cengage/react-magma/pull/2326) | [#2313](https://github.com/cengage/react-magma/pull/2313) | Table | Remove focus from Table with interactive elements |
  | ✅ | [#2327](https://github.com/cengage/react-magma/pull/2327) | [#2314](https://github.com/cengage/react-magma/pull/2314) | DatePicker | Remove `aria-selected`; change announced text |
  | ✅ | [#2329](https://github.com/cengage/react-magma/pull/2329) | [#2321](https://github.com/cengage/react-magma/pull/2321) | MultiSelect & MultiCombobox | Update aria label text |
  | ✅ | [#2334](https://github.com/cengage/react-magma/pull/2334) | [#2334](https://github.com/cengage/react-magma/pull/2334) | EmptyState | Add `headingLevel` prop |
  | ✅ | [#2339](https://github.com/cengage/react-magma/pull/2339) | [#2340](https://github.com/cengage/react-magma/pull/2340) | Select | Select focus border |
  | ✅ | [#2342](https://github.com/cengage/react-magma/pull/2342) | [#2335](https://github.com/cengage/react-magma/pull/2335) | Datagrid | Update aria label and examples |
  | ✅ | [#2343](https://github.com/cengage/react-magma/pull/2343) | [#2331](https://github.com/cengage/react-magma/pull/2331) | Table & Datagrid | Add announcement for the current page |
  | ✅ | [#2347](https://github.com/cengage/react-magma/pull/2347) | [#2349](https://github.com/cengage/react-magma/pull/2349) | Table & Datagrid | Improve a11y selectable/sortable datagrid |
  | ✅ | [#2352](https://github.com/cengage/react-magma/pull/2352) | [#2344](https://github.com/cengage/react-magma/pull/2344) | MultiSelect | Improve accessibility for component |
  | ✅ | [#2359](https://github.com/cengage/react-magma/pull/2359) | [#2348](https://github.com/cengage/react-magma/pull/2348) | Hyperlink | Fix docs issue |
  | ✅ | [#2360](https://github.com/cengage/react-magma/pull/2360) | [#2332](https://github.com/cengage/react-magma/pull/2332) | Dropzone | Fix accessibility issues |
  | ✅ | [#2361](https://github.com/cengage/react-magma/pull/2361) | [#2341](https://github.com/cengage/react-magma/pull/2341) | Tabs & NavTabs | Update focus behavior and aria-labels |
  | ✅ | [#2375](https://github.com/cengage/react-magma/pull/2375) | [#2373](https://github.com/cengage/react-magma/pull/2373) | Docs | Fix docs issues on the Form page |
  | ✅ | [#2376](https://github.com/cengage/react-magma/pull/2376) | [#2374](https://github.com/cengage/react-magma/pull/2374) | Combobox | Docs issues |
  | ✅ | [#2381](https://github.com/cengage/react-magma/pull/2381) | [#2394](https://github.com/cengage/react-magma/pull/2394) | Tabs | Fix doc page + refactor |
  | ✅ | [#2382](https://github.com/cengage/react-magma/pull/2382) | [#2382](https://github.com/cengage/react-magma/pull/2382) | Charts | Add new magma tooltip |
  | ✅ | [#2386](https://github.com/cengage/react-magma/pull/2386) | [#2372](https://github.com/cengage/react-magma/pull/2372) | Multi | Fix doc examples (IconButton, Form, Accordion, …) |
  | ✅ | [#2389](https://github.com/cengage/react-magma/pull/2389) | [#2380](https://github.com/cengage/react-magma/pull/2380) | Popover | Fix accessibility issue |
  | ✅ | [#2392](https://github.com/cengage/react-magma/pull/2392) | [#2366](https://github.com/cengage/react-magma/pull/2366) | MultiCombobox & MultiSelect | Fix issue with clearable components |
  | ✅ | [#2393](https://github.com/cengage/react-magma/pull/2393) | [#2437](https://github.com/cengage/react-magma/pull/2437) | useFocusLock | Update behavior |
  | ✅ | [#2397](https://github.com/cengage/react-magma/pull/2397) | [#2396](https://github.com/cengage/react-magma/pull/2396) | Checkbox | Update doc examples |
  | ✅ | [#2399](https://github.com/cengage/react-magma/pull/2399) | [#2410](https://github.com/cengage/react-magma/pull/2410) | Datagrid & Table | Update the table header aria-label |
  | ✅ | [#2408](https://github.com/cengage/react-magma/pull/2408) | [#2405](https://github.com/cengage/react-magma/pull/2405) | Popover | Fix a11y announcement for MacOS + Safari |
  | ✅ | [#2412](https://github.com/cengage/react-magma/pull/2412) | [#2401](https://github.com/cengage/react-magma/pull/2401) | Combobox, Select, Datagrid | Fix accessibility issues |
  | ✅ | [#2413](https://github.com/cengage/react-magma/pull/2413) | [#2411](https://github.com/cengage/react-magma/pull/2411) | DefinitionList | Update doc example |
  | ✅ | [#2421](https://github.com/cengage/react-magma/pull/2421) | [#2426](https://github.com/cengage/react-magma/pull/2426) | DateFieldInput & TimePicker | Update aria attrs; add Form examples |
  | ✅ | [#2424](https://github.com/cengage/react-magma/pull/2424) | [#2433](https://github.com/cengage/react-magma/pull/2433) | Accordion | Update doc example: delete redundant button role |
  | ✅ | [#2425](https://github.com/cengage/react-magma/pull/2425) | [#2432](https://github.com/cengage/react-magma/pull/2432) | DateFieldInput | Add invalid year error message |
  | ✅ | [#2429](https://github.com/cengage/react-magma/pull/2429) | [#2461](https://github.com/cengage/react-magma/pull/2461) | Tabs | Add focusing Tab during scrolling |
  | ✅ | [#2447](https://github.com/cengage/react-magma/pull/2447) | [#2435](https://github.com/cengage/react-magma/pull/2435) | Badge | Add outline offset on clickable components |
  | ✅ | [#2448](https://github.com/cengage/react-magma/pull/2448) | [#2450](https://github.com/cengage/react-magma/pull/2450) | Deps | Move runtime-only deps out of peerDependencies |
  | ✅ | [#2453](https://github.com/cengage/react-magma/pull/2453) | [#2445](https://github.com/cengage/react-magma/pull/2445) | Datagrid, Table | Fix focus lost when button becomes disabled |
  | ✅ | [#2454](https://github.com/cengage/react-magma/pull/2454) | [#2436](https://github.com/cengage/react-magma/pull/2436) | Modal | Fix Modal not closing after pressing Esc |
  | ✅ | [#2455](https://github.com/cengage/react-magma/pull/2455) | [#2437](https://github.com/cengage/react-magma/pull/2437) | useFocusLock | Fix bug with focus outside |
  | ✅ | [#2474](https://github.com/cengage/react-magma/pull/2474) | [#2463](https://github.com/cengage/react-magma/pull/2463) | Fieldset | Create `Fieldset` component |
  | ✅ | [#2478](https://github.com/cengage/react-magma/pull/2478) | [#2468](https://github.com/cengage/react-magma/pull/2468) | DatePicker | Fix issue with error announcement |
  | ✅ | [#2479](https://github.com/cengage/react-magma/pull/2479) | [#2460](https://github.com/cengage/react-magma/pull/2460) | TreeView | Create `Guide Lines` (`hasGuideLines` prop) |
  | ✅ | [#2481](https://github.com/cengage/react-magma/pull/2481) | [#2469](https://github.com/cengage/react-magma/pull/2469) | Toast | Toast does not close on click or after timeout |
  | ✅ | [#2482](https://github.com/cengage/react-magma/pull/2482) | [#2466](https://github.com/cengage/react-magma/pull/2466) | Drawer | Apply `drawerStyle` prop to Drawer panel |
  | ✅ | [#2487](https://github.com/cengage/react-magma/pull/2487) | [#2487](https://github.com/cengage/react-magma/pull/2487) | TreeView, Checkbox | Improve performance |
  | ✅ | [#2492](https://github.com/cengage/react-magma/pull/2492) | [#2452](https://github.com/cengage/react-magma/pull/2452) | TreeView | Add expansion state announcement |
  | ✅ | [#2495](https://github.com/cengage/react-magma/pull/2495) | [#2495](https://github.com/cengage/react-magma/pull/2495) | CodeSandbox | Fix API request failing |
  | ✅ | [#2498](https://github.com/cengage/react-magma/pull/2498) | [#2490](https://github.com/cengage/react-magma/pull/2490) | ButtonGroup | Add `isList` prop for semantic list rendering |
  | ✅ | [#2500](https://github.com/cengage/react-magma/pull/2500) | [#2491](https://github.com/cengage/react-magma/pull/2491) | DatePicker | Fix issue with error announcement v2 |

  **9 of 167 need action:** 4 cherry-picks ([#2126](https://github.com/cengage/react-magma/pull/2126), [#2273](https://github.com/cengage/react-magma/pull/2273),
  [#2362](https://github.com/cengage/react-magma/pull/2362), [#2464](https://github.com/cengage/react-magma/pull/2464)) + 5 partial ports ([#2248](https://github.com/cengage/react-magma/pull/2248),
  [#2253](https://github.com/cengage/react-magma/pull/2253), [#2346](https://github.com/cengage/react-magma/pull/2346), [#2358](https://github.com/cengage/react-magma/pull/2358),
  [#2475](https://github.com/cengage/react-magma/pull/2475)). 22 are build/CI/release infra to review separately. 136 are confirmed already in V5.