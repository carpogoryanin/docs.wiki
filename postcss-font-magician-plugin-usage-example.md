```
/**
 *
 * Structure
 *
 * ../dev
 *      - gulpfile.js               // config see below
 *      - fonts.css                 // dev css
 *              body {
 *                  font-family: 'Clear Sans';
 *              }
 *
 * ../css
 *      - fonts.css                 // result
 *
 * ../fonts
 *      - ClearSans-Regular.eot     // && other fonts
 */


/**
 * ../dev/gulpfile.js
 */

var postcss = require('gulp-postcss'),
	gulp = require('gulp');

var fontmagic = require('postcss-font-magician');

var processors = [
	fontmagic({
		// hosted: '../fonts' // work incorrect
		custom: require('directory-fonts-complete')('../fonts')
	})
];

gulp.task('css', function () {
	return gulp.src('fonts.css')
		.pipe(postcss(processors))
		.pipe(gulp.dest('../css'));
});
```