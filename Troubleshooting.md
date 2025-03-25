# Troubleshooting:

If you've run into a problem you believe others may run into, please include it and how to solve it here!

## Database Problems:

### Error on Pushing

* If you're receiving errors on ```yarn run db:push``` that imply postgres is running into an error, it is most likely that your connection string is incorrect. 

* Make sure you remove the square brackets around your password, that your password is correct, and you are using the `transaction pooler` link specifically

### Stuck Pulling Schema

* Replace the 6543 in your schema's .env, with 5432, as according to [this](https://github.com/drizzle-team/drizzle-orm/issues/2590#issuecomment-2474146785) random github discussion post

## Frontend Problems:

### JSON Parse Error

* If you are receiving a JSON parse error when trying to create a game, it means that the frontend was not able to connect to supabase. To fix this, run `ngrok http 54321` and copy the forwarding URL it prints out into `EXPO_PUBLIC_SUPABASE_API_URL` in `mobile/.env`

### Unknown at rule @tailwind in global.css

* Make sure you install the VSCode Tailwind CSS IntelliSense extension and at the bottom right, click the button that says `css` and change it to `tailwind css`

### Network Request Failed

This is likely due to your Supabase project being paused, go to your Supabase Dashboard to restore your project.
