# z001 The Power Of Bundling
The goal of this set of examples is to demonstrate how useful bundling is and how easy webpack makes bundling.

Bundling is very useful because organizing code into files and directories can make code easy to understand and explain.  Also code tends to grow organically (unfortunately) to the directory structure and file naming changes quite often. In many cases developers avoid refactoring directory structures do to complications.  Using webpack to bundle your code can make this take task much easier.

Bundling is also useful because it allows the developer to control how code is combined for the browsers.  Most browsers can download 4-6 files at the same time. So webpack makes it easy to take a large number of files and combine them into 4-6 files.  Most websites either have one giant file or dozens of little files.  Webpack can give you more control over this.