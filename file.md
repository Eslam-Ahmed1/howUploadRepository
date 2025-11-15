

  # make repository from scratch 
1. make folder in your local device
2. open this folder using git or terminla ( if use linux) 
3. write in terminal ( git init ) to make local repository 
4. make new repository in github
5. write in terminal this comman
   - git branch -M main ( change master branch to main)
   - git remote add <name of remote repository> <your github repository (git@githbul. com:......)
   - ssh-keygen -t ed25519 -C "your_email@example.com" (generate ssh hash key)
   - clip < ~/.ssh/id_ed25519.pub (copy public key)
6. go to github make new key paste this key 
7.  (write in terminal this comman) git push origin_SSH main
