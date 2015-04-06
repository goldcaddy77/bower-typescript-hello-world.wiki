Setup: Creating github repo
Create module and then:
git clone git@github.com:goldcaddy77/bower-typescript-hello-world.git


###Step 1: Create hello world test
Good resource: http://bower.io/docs/creating-packages/
bower init
follow the bouncing ball

module/ folder - contains bower module
     main file -> main.js

app/ folder - contains app consuming this
     index.html

###Step 2: Make updates

Make update to JS file in module, reload --> nothing

Make change, `bower update` --> nothing

Make change, commit (or with no edit), cd app, `bower update` --> GOOD

`bower link -h`

/ (root) folder --> bower link (creates global link)

cd app
bower link bower-typescript-hello-world

Now in main module change main.js.  Changes reflected immediately

### Step 3: Add gulp + typescript
https://github.com/dataxu/dxng/pull/252/files

Add references for gulp
Install gulp (need NPM, gulp, typescript, others?)


You'll need gulp installed:
https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md

### Step 4: Pushing the package publicly
Good reference: http://bower.io/docs/creating-packages/

1) Test changing ts file changes module file.  GOOD
2) Do checklist above
3) Register

tag the Git commit:

```
git tag -a v0.0.1 -m "Release - Version 0.0.1"# push to GitHub git push origin master --tags 
```

Register the package with bower:

```
bower register bower-typescript-hello-world git@github.com:goldcaddy77/bower-typescript-hello-world.git
```

### Step 5: Test in a new project

In a new folder, create two files

bower.json

{
  "name": "test",
  "description": "testing our component",
  "main": "index.html",
  "private": true,
  "dependencies": {
    "bower-typescript-hello-world": "0.0.1"
  }
}

index.html

<html>
<head>
  <script src="bower_components/bower-typescript-hello-world/dist/main.js"></script>
</head>
<body>
</body>
</html>



run `open index.html`

should see "Bower TypeScript hello world!"

### Step 6: Make changes to your module

1) update main.ts (change message)
2) Run gulp to build changes
3) Update package.json and bower.json
4) git add .
5) git commit -m "Step 4: updated module code"

git tag -a v0.0.1 -m "Release - Version 0.0.1"

https://www.npmjs.com/package/gulp-tag-version

### Step 7: Test that the changes took correctly

REPEAT STEP 5

### Step 8: Versioning the better way
https://www.npmjs.com/package/gulp-tag-version

Good stuff here if we want to put the new version number in the commit message:  http://stackoverflow.com/a/26454939/1169948

Note:  Have to manually push still with tags
git push origin master --tags

### Step 9: Convert to a TypeScript module

Simple, this attaches to the global scope:

module BowerTypeScript {

  export class HelloWorld {

    constructor() {
      alert('Hello World');
    }

  }

}


### Step 10: Prompt before bumping the package version and tagging

### Step 11: Add tests


