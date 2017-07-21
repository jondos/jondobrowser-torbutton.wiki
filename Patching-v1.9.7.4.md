# 1. Maintenance
When a new release of Torbutton becomes available, we pull the change to this repository's master branch, make a new branch out of the new release, apply our patch, commit the change to the new branch and tag the commit for later use.  
e.g. When a new release 1.9.7.4 is available, we take the following steps to update this repository.
```bash
git checkout -b 1.9.7.4-branch 1.9.7.4
# apply patch (Please refer to Patching section)
...
git commit -m "patched some stuff"
# tag and sign the last commit
git tag -a "1.9.7.4-jondo" [last commit hash]
git config --local user.signingkey [gpgkey hash]
git tag -s "1.9.7.4-jondo" -m "patched some stuff"
# push to remote
git push origin 1.9.7.4-branch
git push --tags
```
For more information on updating this repository, please refer to this [wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-to-tag-and-sign-a-commit).  

# 2. Patching
Differences between this repository and the original Torbutton can easily be seen by comparing their source codes. (Please compare the same version, e.g., `git diff 1.9.7.4 1.9.7.4-jondo`.)  

## Most of those differences are just brand-related strings.  
These strings can be changed automatically.
```bash
 git grep -l 'About Torbutton' | xargs sed -i 's/About Torbutton/About JonDo addon/g'
 git grep -l 'About Tor Browser' | xargs sed -i 's/About Tor Browser/About JonDoBrowser/g'
 git grep -l 'About Tor' | xargs sed -i 's/About Tor/About JonDoBrowser/g'
 git grep -l 'TorBrowser' | xargs sed -i 's/TorBrowser/JonDoBrowser/g'
 git grep -l 'Tor Browser' | xargs sed -i 's/Tor Browser/JonDoBrowser/g'
 git grep -l 'Tor-Browser' | xargs sed -i 's/Tor-Browser/JonDoBrowser/g'
 git grep -l 'Tor Project' | xargs sed -i 's/Tor Project/JonDos GmbH/g'
 git grep -l 'Firefox and the Firefox logos are trademarks of the Mozilla Foundation.' | xargs sed -i 's/Firefox and the  Firefox logos are trademarks of the Mozilla Foundation./JonDoBrowser and the JonDoBrowser logos are trademarks of JonDos GmbH, Germany./g'
 git grep -l 'Tor-Projekt' | xargs sed -i 's/Tor-Projekt/JonDos GmbH/g'
```

## Some strings and images should be cloned from [jondobrowser-jondobutton](https://github.com/jondos/jondobrowser-jondobutton/) project.
Clone jondobrowser-jondobutton project to your local storage.
Follow these steps to complete patching.
```bash
cp path/to/jondobrowser-jondobutton/src/chrome/locale/en/about* ./src/chrome/locale/en/
cp path/to/jondobrowser-jondobutton/src/chrome/locale/de/about* ./src/chrome/locale/de/
cp path/to/jondobrowser-jondobutton/src/chrome/locale/en/brand* ./src/chrome/locale/en/
cp path/to/jondobrowser-jondobutton/src/chrome/locale/de/brand* ./src/chrome/locale/de/
cp path/to/jondobrowser-jondobutton/src/chrome/skin/* ./src/chrome/skin/
```