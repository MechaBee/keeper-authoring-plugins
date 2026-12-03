# View Navigation Reference

Top-level `nav` controls global navigation:

```yaml
nav:
  visible: false
  title: Optional alternate label
  order: 20
  icon: clock             # optional; a supported icon for the menu entry / icon rail
  group: admin            # optional — buckets this view in the left menu
  preserve_route_keys: [tenantId]
```

`nav.icon` is one of the [supported icons](#supported-icons) shown beside the label in the left menu and alone when the menu
collapses to its icon rail. Set it on every menu-mode view so the icon rail reads cleanly; an unset
view falls back to a letter monogram there.

### Supported icons

Keeper draws only these lucide names, in app tiles (`app.yaml` `icon`), menu entries
(`nav.icon`), menu groups (`nav.group.icon`) and layout tabs (`tabs[].icon`). Any other name shows
as blank, and verification reports it as `ICON_NOT_SUPPORTED`. Give every entry of a menu group an
icon, or none, so the labels line up.

`activity`, `air-vent`, `alarm-clock`, `archive`, `badge-check`, `badge-percent`, `banknote`, `bar-chart`, `bar-chart-3`, `book-open`, `bot`, `boxes`, `briefcase`, `bug`, `building-2`, `calendar`, `calendar-clock`, `calendar-range`, `chart-column`, `check`, `check-circle`, `circle-alert`, `clipboard-list`, `clock`, `columns-3`, `credit-card`, `database`, `eye`, `file-text`, `file-warning`, `flask-conical`, `folder`, `folder-kanban`, `folder-open`, `folder-tree`, `github`, `globe`, `hammer`, `hand-coins`, `hard-hat`, `heart-pulse`, `history`, `image`, `inbox`, `kanban`, `layers`, `layout-dashboard`, `layout-grid`, `library`, `link`, `list`, `list-checks`, `list-plus`, `list-todo`, `mail`, `map`, `message-circle`, `notebook`, `notebook-pen`, `package`, `panels-top-left`, `pause`, `percent`, `phone`, `play`, `receipt`, `receipt-text`, `repeat`, `scale`, `send`, `server`, `settings`, `shapes`, `shield`, `shield-check`, `signal-high`, `sliders-horizontal`, `sparkles`, `stethoscope`, `sticky-note`, `table`, `tags`, `target`, `trending-up`, `truck`, `upload`, `user`, `users`, `wallet`, `wand-sparkles`, `wrench`

All keys are optional. `visible: false` hides a contextual destination. Omitting `nav`, or omitting
`visible`, leaves the view visible. Never use `view.nav` or `view.show_in_nav`; the runtime ignores
both shapes.
`preserve_route_keys` is `"*"` or a list of safe route keys. It limits both the route values and the
synced `route_state` the current view carries into this one. Use `[]` when another view uses the
same route key with a different meaning (one view's `period` is a month key, this view's a record id).

## Grouped left menu

By default visible peers render as a flat pill switcher. The moment **any** visible view declares a
`nav.group`, the app switches to a responsive left menu (a mobile drawer on small screens): ungrouped
views sit at the top and each group is a collapsible submenu. The framework owns the switcher — do
not build navigation into a component.

`nav.group` is a group id (a safe identifier, humanized for the label) or an object with display
overrides:

```yaml
nav:
  order: 45
  group:
    id: admin
    label: Administration   # optional; defaults to the humanized id
    icon: shield            # optional supported icon
    order: 90               # optional; orders the group among its peers
```

Members of a group share its id. Group order is the explicit `group.order` if any member sets one,
otherwise the smallest member `order`; item order within a group follows each member's `nav.order`.
Group visibility is derived: a group appears only when the viewer can open at least one of its
members, so per-view `access.allowed_roles` already gates the menu — an admin-only group simply does
not render for other roles. Keep it to a single level of grouping.

When the viewer can manage app access, Keeper appends a platform-owned
**Administration → Members** entry to the grouped menu. It opens the same membership controls as
the header's **Access & sharing** action. Do not create a duplicate app view merely to expose app
membership; an app-owned people/profile view should contain only optional domain metadata.

Use the framework view switcher for ordinary visible peers. Use a toolbar `link` or a `navigate`
component action for a hidden destination or contextual jump. Contextual actions must pass required
ids explicitly:

```yaml
- type: navigate
  viewId: item-detail
  query:
    itemId:
      bind: record.id
```

Navigation replaces route params with the supplied query plus `workspaceId`; unrelated params are
not preserved automatically. `null` and empty strings are omitted, while `0` and `false` remain.
The destination view must bind the query through `route_state` or directly through `route.*`.

A queryless toolbar link to a visible peer duplicates global navigation and produces a warning.
A queryless link to a hidden Add/Create destination is permitted when it is the only way to reach
that screen.
