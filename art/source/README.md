# How the pictures are made

`board.html` and `banners.html` draw every frame. They run inside a copy of [plompee.github.io](https://github.com/plompee/plompee.github.io), because they use its fonts and 3D parts. The frames become animated WebP files with ffmpeg.

The numbers in them come from the projects: the search for "violin" is a recorded run of Smallworld, and the squares in Hijack Bench are its 60 attacks per defence on Qwen3 4B.
