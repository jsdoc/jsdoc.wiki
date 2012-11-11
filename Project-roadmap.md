This page provides a high-level roadmap for future improvements to JSDoc. See the [issues page](/jsdoc3/jsdoc/issues) for details about other features and bug fixes that are being considered.

To propose additions or changes to the roadmap, please [file a new issue](/jsdoc3/jsdoc/issues) or post a message to the [JSDoc mailing list](https://groups.google.com/forum/#!forum/jsdoc-users).

# Version 3.1 (November 2012) #

1. Improve compatibility with [Google Closure Compiler](http://code.google.com/closure/compiler/docs/js-for-compiler.html#tags). ([#152](https://github.com/jsdoc3/jsdoc/issues/152))
    + Integrate the [Catharsis](https://github.com/hegemonic/catharsis) parser.
    + Link to other types as appropriate. Example: If the classes `Foo` and `Bar` are documented, `Array.<(Foo|Bar)>` should link to the docs for those classes.
2. Prepare for Node.js compatibility.
    + Complete all known API changes that could break templates/plugins. Example: `fs` module changes ([#211](https://github.com/jsdoc3/jsdoc/issues/211)).
    + Reorganize the tree as a Node.js-style project, and isolate Rhino-specific code ([#210](https://github.com/jsdoc3/jsdoc/issues/210)).

TODO: Add previously completed improvements.

# Version 3.2 (January 2013) #

1. Support JSDoc on Node.js.
    + Integrate a new JS parser in addition to (or instead of) Rhino's built-in parser.
    + Ensure that JSDoc passes all unit tests on Node.js 0.8.x.
    + Publish JSDoc to [npm](https://npmjs.org/).

TODO: complete!

# Archived roadmaps #

[[Version 3.0 roadmap]]