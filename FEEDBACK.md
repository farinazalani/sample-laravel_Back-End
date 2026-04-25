# Feedback

## Candidate Information
- **Name**: NurFarina Binti Mohd Zalani
- **Tasks Chosen**: Task 1, Task 2, Task 3, Task 4, Task 5

---

## Approach

### Task 1: Remember Me Function
- Used Laravel's built‑in `Auth::attempt()` with the `$remember` parameter.
- Added a checkbox in the login form and passed its value to the controller.
- Verified session persistence across browser restarts.

### Task 2: Route Protection (Guest‑Only Pages)
- Added authentication check in `showLoginForm()` method.
- Redirected authenticated Admins to `/admin/post/list` if they attempt to access `/login`.
- Ensured guest‑only pages are inaccessible once logged in.

### Task 3: Quick Publish Toggle
- Added a dedicated route `PATCH /admin/post/toggle-publish/{post}`.
- Controller method toggles `is_published` field.
- Added button with confirmation dialog and flash success message.
- Status badge dynamically reflects status (Published / Draft).

### Task 4: Featured Image
- Extended `posts` migration with `featured_image` column.
- Updated Post model `fillable` attributes.
- Modified form to support image upload (`multipart/form-data`).
- Stored images in `public/uploads/posts` folder.
- Displayed thumbnails in listing view with Tailwind styling.
- Added delete functionality to remove images when post deleted.

### Task 5: Admin Manager
- Created `AdminManagerController` with `create` and `store` methods.
- Restricted access to `administrator` role only using middleware.
- Added form for new Admin registration with role assignment.
- Passwords hashed using `Hash::make()`.
- Linked navigation button from Post Management page.

---

## Assumptions
- Seeded Admin (`admin@comp.com`) is the only initial user.
- Roles (`administrator`, `editor`, `author`, `contributor`, `viewer`) are pre‑seeded.
- File uploads are stored locally, not on S3.
- Only image formats (`jpg`, `png`, `jpeg`, `gif`) allowed, max size 2MB.
- XAMPP setup assumed with MySQL.

---

## Limitations
- No advanced validation for image dimensions or file types beyond basic checks.
- Quick Publish toggle uses page reload, not AJAX.
- Admin Manager only supports **creation** of new Admins (no editing or deletion).
- No automated tests included due to time constraints.
- UI is functional but minimal — not optimized for advanced UX.

---

## Challenges
- **Database Connection**: Initial MySQL connection issues due to wrong DB_HOST in .env.
- **Migration Issues**: Role_id column already existed, had to add check.
- **Controller Not Found**: Had to run `composer dump-autoload` after creating controller.
- **View Not Found**: Had to create `admin/admins/` folder manually.
- **Roles Empty**: Had to add roles via seeder or phpMyAdmin.
- **Undefined Variable**: Removed role field from create post view.

---

## Improvements (If Given More Time)
- Add unit and feature tests for authentication, post toggle, and role enforcement.
- Implement search/filter functionality for posts.
- Add post detail page (`/post/{id}`) with featured image display.
- Improve error handling (invalid uploads, failed toggles).
- Use soft deletes for posts instead of hard deletes.
- Refactor Blade templates into reusable components.
- Add email notifications for Contributors when drafts are published.
- Use AJAX for Quick Publish toggle to avoid page reload.

---

## Additional Notes
- Focused on **logic and coding practices** rather than UI polish.
- Followed Laravel conventions for controllers, migrations, and Eloquent models.
- Prioritized security with hashed passwords, middleware, and CSRF protection.
- Structured FEEDBACK.md to clearly document approach, assumptions, and improvements.
- All 5 tasks completed and tested successfully.
