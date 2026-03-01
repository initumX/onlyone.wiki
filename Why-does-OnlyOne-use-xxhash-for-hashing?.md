One of the requirements for OnlyOne is xxHash. I compared the speed of XXHASH (it is not cryptographic), BLAKE3 and MD5 algorithms using 10,000 files ranging from 100 KB to 5 MB. The total size of the test files is 24.6 GB (my CPU is Intel Core i7-6700K)  
<img width="528" height="439" alt="algorithms" src="https://github.com/user-attachments/assets/49f001c8-19c1-449b-8cb1-56978b4b6a23" />  

### Why not BLAKE3? 
Crypto-level security is only needed against intentional tampering. For finding duplicates on your PC, it's overkill and slows things down (-30% of speed compared with xxhash).


