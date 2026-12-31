# Ports reference

A searchable static reference of network protocols by port number, based on the [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml), last updated 2026-12-29.

The registry CSV contains 14,554 rows. After omitting 1,082 service-name rows without ports and merging transport protocols and identical adjacent unassigned ports, the page contains 8,037 registry entries, plus one row for the dynamic range defined in IANA's registry notes. Legacy, common-use and other editorial annotations are separate from the official registry data.

## Use

Open `index.html` in a browser. All CSS, JavaScript and data are included in this single file; no build step or server is required. The page follows the browser's light or dark preference.

Search by port number (for example `23`, `53/udp` or `500-550`), service name or description. Filter by port range, transport or status. Unassigned ports are hidden by default, except when searching for an exact port or port range; use the toggle to show them.

## Publish

Upload `index.html` to a GitHub repository and enable GitHub Pages for the branch and folder containing it.
