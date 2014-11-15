#Integrating a plug-in into the JCrypTool repository

The following task has to be executed by a JCrypTool Core or Crypto member with write access to our repositories core and crypto. As a plug-in developer, you do not have sufficient rights to do this!

1. **git remote add -f _\[remote name] \[remote url]_**
    Check with **git remote** for success, list must contain the new remote repository
2. **git merge -s ours --no-commit _\[remote name]_/master**
3. **git read-tree --prefix= -u _\[remote name]_/master**
4. **git commit -m "message"**
5. **git push**
6. **git remote remove _\[remote name]_**