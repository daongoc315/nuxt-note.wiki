yarn add stylus stylus-loader
or npm install --save-dev stylus stylus-loader.

made app.styl in assets folder
 exp:

@require '~vuetify/src/stylus/settings/_colors'

$theme := {
  primary:     $red.darken-2
  accent:      $red.accent-2
  secondary:   $grey.lighten-1
  info:        $blue.lighten-1
  warning:     $amber.darken-2
  error:       $red.accent-4
  success:     $green.lighten-2
}


// Import Vuetify styling
@require '~vuetify/src/stylus/main'




in nuxt.config  should add 

  css: ['~assets/app.styl'],


build: {

    cssSourceMap: false, // add this into the nuxt.config

    extend (config) {

      config.devtool = false

    },


