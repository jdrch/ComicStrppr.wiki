* Read working directory from .conf file (Bash)
* Switch to working directory (Bash)
* For each file in working directory (Bash)
  * If file extension is ZIP or RAR, move to the next file
  * If file extension is CBZ, rename file with extension ZIP, then move to the next file
  * If file extension is CBR, rename file with extension RAR, then move to the next file
* For each file in the working directory (Bash)
  * If file extension is not ZIP or RAR, move to the next file
  * If file extension is ZIP or RAR, extract to current path with automatic rename
* Flatten any resulting child directories so that all file contents are in the same working directory (Bash)
* Read the minimum resolution from the .conf file (Python)
* For each image file in the working directory (Python)
  * If file has no resolution, move to next file
  * If resolution ≥ minimum resolution, move to the next file 
  * If resolution < minimum resolution, delete file and move to the next file 
* Exit (Bash)
