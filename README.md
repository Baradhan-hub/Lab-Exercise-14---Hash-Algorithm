# Lab-Exercise-14---Hash-Algorithm
# AIM:
To implement HASH ALGORITHM

# ALGORITHM:
1.Hash Algorithm is used to convert input data (message) into a fixed-size string, typically a hash value, which uniquely represents the original data.

2.Initialization:
  Choose a hash function ( H ) (e.g., SHA-256, MD5, etc.).
  The message ( M ) to be hashed is input.
  
3.Message Preprocessing:
  Break the message ( M ) into fixed-size blocks. If necessary, pad the message to make it compatible with the block size required by the hash function.
  For example, in SHA-256, the message is padded to ensure that its length is a multiple of 512 bits.
  
4.Hash Calculation:
  Process the message block by block, applying the hash function ( H ) iteratively to produce an intermediate hash value.
  For SHA-256, each block is processed through a series of logical operations, bitwise manipulations, and modular additions.
  
5.Output:
  After all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256).
  The resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.
  
6.Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value

# PROGRAM:
```
import hashlib
message = input("Enter the message: ")
data = message.encode()
hash_object = hashlib.sha512(data)
print("Original Message:", message)
print("Hash Value:", hash_object.hexdigest())
```

# OUTPUT:
#  OUTPUT BIT : SHA512
<img width="1071" height="177" alt="image" src="https://github.com/user-attachments/assets/e53eff8d-74f8-4c1b-88db-7c837ab9fc73" />
# OUTPUT BIT: SHA256
<img width="913" height="117" alt="image" src="https://github.com/user-attachments/assets/4fc1773e-56ea-488d-9a5c-7cdaf4826c04" />

# RESULT:
The program is executed successfully.
