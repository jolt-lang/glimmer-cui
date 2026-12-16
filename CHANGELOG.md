# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A glimmer backend for CUI. Requiring `glimmer-cui.core` installs it, and
  `glimmer.core/run` opens a window. Components and ratoms work as they do in
  other glimmer backends, built on cui-jolt's binding.
- A retained widget tree. A component re-renders only when a ratom it read
  changes, and each node's options are encoded once per props change, so a
  frame is a replay of closures that call CUI with pointers already built.
- Out-parameters held in node-owned cells: a switch's bool, a slider's float,
  an input's text buffer, and struct, array and growable-array parameters. A
  patch overwrites a cell only when its prop changed, so input in progress
  survives a re-render.
- Events collected during the frame's replay and handled after it, so a
  handler's `swap!` never reshapes the tree mid-frame. Each leaf gets its own
  CUI id scope, so focus, caret and animation state follow a node through keyed
  reorders.
- A tag for every CUI component, generated from CUI's headers by
  `gen/gen_tags.py` into `src/glimmer_cui/tags.clj`. Grid and tree cells and
  node-editor pins are included.
- `glimmer-cui.protocols`, for the components a plain begin, children, end
  replay can't express. Virtual lists, data grids and tree tables take a `:row`
  function and mount glimmer subtrees for the rows CUI reports in view,
  unmounting rows that scroll away. Kanban boards, reorderable lists, swipe
  items, card stacks and the node editor report their end results and queries
  as events.
- Escape hatches: `with-ui`, `:cui/immediate` and `:ref`.
- A `swap!` from an nREPL eval or a worker thread wakes a window loop that is
  waiting for input, through CUI's `cui_app_wake`.
- The tags CUI bb7793b adds: `:canvas`, `:title-bar`, `:table-group-row`,
  `:board-item`, `:board-link`, `:board-menu` and `:tree-table-menu`, and the
  `:focus-scope` and `:click-on-press-scope` containers. Its new `:plain`
  options reach the tags that have them.
- A headless test harness with drag and scroll helpers, a set of examples
  including a settings screen and a dashboard whose ticker thread exercises the
  wake, and benchmarks against cui-jolt's direct mode and a C floor.
- CI that builds libcui and runs the headless suite.
- `glimmer-cui.protocols/row-roots`: the root nodes of the rows a virtual
  list, data grid or tree table has mounted, in `mounted-rows` order. Code that
  walks the node tree can reach what the rows draw, and reading them mounts
  nothing.
