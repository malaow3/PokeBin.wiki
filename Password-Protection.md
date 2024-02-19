# Password Protection on PokeBin!
###### Posted: FEB-18-2024
---
## Passwords, live now!
After the initial release of PokeBin, there was some valid points brought up regarding data storage privacy. To provide users the choice of whether they want their data kept private, I've gone ahead and added password protection for pastes. When you enter a password along with a paste, you will be prompted for the password again when you try to fetch the data. 

This feature is live now so please give it a look! If you notice any bugs/issues/general weirdness, please reach out to me or create an issue here on GitHub!

For anyone interested in how the password protection works, feel free to read on!
Thanks again for all the support!

## How it works?
When you provide a password, all of your paste information (the actual content + metadata) gets encrypted and sent to the server. When it is saved, the encrypted content is stored on the database along with a "flag" marking it as encrypted. This is only used so that the handling of encrypted vs. decrypted data can be done properly.

When you request the data back from the server, if it's marked as encrypted data you will be required to enter a password. Assuming you enter the proper credentials, the data then gets decoded client side. For non-encrypted data, this processing is done on the server. 

### Possible issues
This implementation has three pitfalls. 
1. There is a duplication of logic between the server and client. In the future, I will potentially de-duplicate this.
2. Importing and exporting to Showdown will become a bit more difficult (in the future, but again, that's a problem for me -- not for the end user).
3. Saving a lot of pastes with passwords will make keeping track of them annoying. 

### Other implementation ideas
So why did I end up with this implementation? Simple, this is the most end-to-end secure. 
Some other ideas I had are outlined below (as well as why they CANNOT work).
1. Pass data as a url parameter - for example, `pokebin.com/abcde?pass=some_password` ; This is not secure since the password would be leaked in server logs when inspecting routing traffic. 
2. Sending the password to the server to decrypt - This isn't secure since you never want the password to be on the server.

With those two considerations in mind, I think the approach I took is the most straightforward and truly safe. 

This was a fun problem to tackle! Thanks for reading this far and hopefully this encourages people to give PokeBin a try!