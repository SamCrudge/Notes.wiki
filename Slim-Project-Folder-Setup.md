# File Structure

````
Project Folder {
     css {
     js {
         dist {
         main.ts
     scss {
     tsconfig.json {
}
````

# tsconfig.json
````
{
  "files": [
    "app/js/main.ts"
  ],
  "compilerOption": {
    "noImplicitAny": true,
    "target": "es5"
  }
}
````


# Gulp Installs

````
npm install -g gulp

npm install babel

npm install sass

````

# gulpfile.js

````
var gulp = require('gulp');
var sass = require('gulp-sass');
var sourcemaps = require('gulp-sourcemaps');
var gts = require('gulp-typescript');
var tsProject = gts.createProject("tsconfig.json");
// var babel = require("gulp-babel");
// function babelCompile() {
//     return gulp.src("app/js/*.js")
//         .pipe(sourcemaps.init())
//         .pipe(babel())
//         .pipe(sourcemaps.write("."))
//         .pipe(gulp.dest("app/js/dist"));
// }
function sassCompile(cb) {
    return gulp.src('app/scss/style.scss')
        .pipe(sourcemaps.init())
        .pipe(sass()) // Converts Sass to CSS with gulp-sass
        .pipe(sourcemaps.write())
        .pipe(gulp.dest('app/css'));
    cb();
}
function typescript(cb) {
    return tsProject.src()
        .pipe(tsProject())
        .js.pipe(gulp.dest("app/js/dist"))
    cb();
}
function watch() {
    gulp.watch('app/scss/**/*.scss', sassCompile);
    gulp.watch('app/js/*.ts', typescript);
    // gulp.watch('app/js/*.js', babelCompile);
}
exports.watch = watch;
exports.sass = sassCompile;
exports.ts = typescript;
// exports.babel = babelCompile;

````