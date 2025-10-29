https://github.com/CSCI-40500-Fall-2025/project-project-16/blob/83a954005178a0e1a6147bad15db9af4dd787cea/server/helpers.py#L30

In this function we add input validation for a username for an account being made. It validates by these rules:

2 to 40 characters
Starts with a letter
May contain letters, hyphen (-), or apostrophe (')
Supports accented letters

https://github.com/CSCI-40500-Fall-2025/project-project-16/blob/83a954005178a0e1a6147bad15db9af4dd787cea/server/helpers.py#L9-L30

Here as well, it filters out potentially bad words from a comment.

Right now we have made these just helper functions, as we are still working on implementing the features for being able to publish and rate songs, but when those are implemented, these helper functions will be used to validate username input and comment input. 