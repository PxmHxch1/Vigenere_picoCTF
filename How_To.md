This challenge is about decrypting a text encoded with the Vigenère Cipher.
We are given a file that contains an encrypted text which looks similar to a picoCTF flag but scrambled.
A hint inside the file points to the Wikipedia page for the Vigenère Cipher.

The task is to decrypt the given ciphertext using the correct key provided in the challenge.


https://play.picoctf.org/practice/challenge/316?difficulty=2&page=8
<img width="975" height="701" alt="image" src="https://github.com/user-attachments/assets/d219f362-dc82-47f1-9ae2-ad2b967d2073" />

Steps:
1.Download the file from the challenge page.

<img width="431" height="194" alt="image" src="https://github.com/user-attachments/assets/4f303b01-353a-410c-99f0-293b24052826" />


2.Open the file to inspect its contents — the text looks like a scrambled picoCTF flag.

<img width="1379" height="981" alt="image" src="https://github.com/user-attachments/assets/aa003a6c-5ed5-43e1-a20a-65cd7245a735" />


3.Inside the file, there’s a hint pointing to Wikipedia: Vigenère Cipher.

<img width="311" height="221" alt="image" src="https://github.com/user-attachments/assets/c1dd01dd-e545-485d-9689-4fbcdc582461" />


4.Search for Vigenère Cipher online and use the tool at 

<img width="925" height="205" alt="image" src="https://github.com/user-attachments/assets/c44c2839-50d2-4130-9025-02683db47be2" />

<img width="1920" height="762" alt="image" src="https://github.com/user-attachments/assets/4634082c-0abe-4cc9-a39c-8cf0e011ca2e" />

5.Copy the ciphertext from the file and paste it into the tool.

<img width="1353" height="961" alt="image" src="https://github.com/user-attachments/assets/61956945-445c-4c41-99c5-61b29f73f86f" />

6.Enter the key given in the challenge: CYLAB.

<img width="556" height="366" alt="image" src="https://github.com/user-attachments/assets/90cd7b0f-b858-443a-b3b4-0f00ef106299" />

7.Click Decrypt.

<img width="426" height="141" alt="image" src="https://github.com/user-attachments/assets/dcba7881-57c3-4dad-8bc1-9a38c040dbbe" />


8.The tool returns the decrypted plaintext, which reveals the correct flag in the format:

<img width="973" height="707" alt="image" src="https://github.com/user-attachments/assets/346472f1-4ca6-4498-a810-952773d3e175" />



