Don't forget to use npm install for any issues related to missing dependencies.

* AWS bucket uploads
--> npm install aws-sdk

* ng2-animate-on-scroll
--> npm install ng2-animate-on-scroll --save

* Google maps API
--> npm install --save@types/googlemaps

* Also If you are still running into any issues, in your tsconfig.app.json
under compiler options put in --- "types": ["node", "@types/googlemaps]

* Also include a ----- (window as any).global = window; ----- in polyfills.ts if you're still running into any issues.