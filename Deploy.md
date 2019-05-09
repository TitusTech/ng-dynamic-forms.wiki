# Set up environment
Create `~/.npmrc` with the following content:
```
registry=http://58.69.174.15:8185/nexus/content/repositories/npm-internal/

init.author.name = Titus Global Tech

always-auth=true
email=...
_auth=...
```
where the `email` should be set to your email address and `_auth` should be set to the output of this command:
```
echo -n 'user:password' | base64
```
where `user` and `password` are your Nexus credentials.

# Deploy version ^6.2.x
1. Clone the Git repository:
```
git clone https://github.com/udos86/ng-dynamic-forms.git
cd ng-dynamic-forms
```

2. Install the dependencies:
```
npm i
```

3. Build the packages:
```
npm run build:packages
```

4. Publish to Nexus:
```
npm publish ./dist/@ng-dynamic-forms/core/
npm publish ./dist/@ng-dynamic-forms/ui-primeng/
```
> OR to publish everything (but first need to update version numbers and add registry URL into the package.json files):
> ```
> npm publish
> ```

# Dependencies
In the dependent project run:
```
npm --registry http://58.69.174.15:8185/nexus/content/repositories/npm-internal/ install
```