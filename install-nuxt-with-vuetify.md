

 install vue cli :
npm install -g @vue/cli

 install nuxt:

vue init nuxt-community/starter-template <project-name>

https://nuxtjs.org/guide/installation/

 install axios

npm install --save-dev axios

 install vuetify

npm install --save-dev vuetify

setup file nuxt.config.js

 setup font roboto

`head: {
    title: 'acb-web',
    meta: [
      { charset: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { hid: 'description', name: 'description', content: 'web for acb win' }
    ],
    link: [
      { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
      {rel: 'stylesheet', href: 'https://fonts.googleapis.com/css?family=Roboto:300,400,500,700|Material+Icons'}
    ]
  },
`

 `setup vendor 
  build: {
    vendor: ['axios','vuetify'],
setup plugin
 plugins: ['~plugins/vuetify.js'],`







