`git checkout production`
`git rebase origin/production`
`git branch staging production -f`
`git push origin staging -f`

checkout prod, rebase origin prod onto prod, create new branch from production called staging, checkout staging and push to origin staging