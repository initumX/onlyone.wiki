## OnlyOne Search Strategy
1. Initial Scanning & Size Grouping  
First, the scanner processes files according to filter settings, skipping empty files and symbolic links. At this stage, a dictionary is created where the key is the file size, and the value is a list of file paths matching that size exactly. This results in a dictionary of potential duplicate groups. Files within each group share the same size.
2. Filtering False Positives  
However, matching sizes could be coincidental, so these groups must be filtered to remove false positives. The groups undergo grouping again, but instead of size, the hash of the first N kilobytes is calculated. If the hash differs, the file is excluded from the group. If fewer than two files remain in a group, the group is discarded.
3. Multi-Stage Hash Verification  
However, the hash of the file's beginning could also match coincidentally. Therefore, the remaining groups require further verification. We perform the same grouping again, but using the hash from the middle of the file instead of the beginning. The process repeats: groups with fewer than two files are removed.  
Collisions are still possible, especially with large file sets. Therefore, we perform this process a third time on the surviving groups, using the hash from the end of the file as the dictionary key. After these steps, the groups will contain only files that are highly likely to be duplicates.  
4. Full Hash Mode (Optional)  
If 100% certainty is required, the FULL mode can be used, which performs a final grouping based on the full file hash.  
5. Optimization for Small Files  
One might argue that with this approach, small files will be hashed multiple times, even though once would suffice. In reality, they will not. The program includes an early confirmation mechanism (for files no larger than three times the chunk size). Small files are hashed only as much as necessary.

## Chunk Usage: Partial Hash vs. FULL Mode
### Partial Hash Stages
During the partial hash stages, the chunk size serves to quickly reduce the number of potential duplicates without computing the full file hash each time. The hash is calculated only within the chunk boundaries. For example, with a 64 KB chunk, the hash is computed over just the 64 KB of data.
### FULL mode
In FULL hashing(the last stage of FULL mode), however, the chunk serves a different purpose: it enables streaming processing without loading the entire file into memory. The file is read and hashed incrementally in chunks (e.g., 256 KB), keeping memory usage low regardless of file size. This is why FULL hash stage uses fixed 256KB chunk size