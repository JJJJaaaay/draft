# GradeHub Login/Register UI Update

This repository contains a UI-only patch for the GradeHub login and registration screens.

## Files
- `gradehub-login-ui.patch` — applies the CSS and Blade view changes to the matching GradeHub source tree.
- `public/images/gradehub-campus-login.jpg` — campus background image used by the refreshed login/register screen.

## Apply the update
From the root of your existing GradeHub project, copy the image into `public/images/` and run:

```bash
git apply gradehub-login-ui.patch
```

The patch changes only `public/css/app.css` and `resources/views/auth/login.blade.php`. No authentication controllers, routes, database schema, or login/register validation logic are changed.

The original complete GradeHub application is not included in this repository; this repository contains the UI patch and its required background asset only.
