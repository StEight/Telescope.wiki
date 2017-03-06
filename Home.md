# How this works

We are hosting our site on [Heroku](https://heroku.com/), using Telescope. Nova is the "new, React-based version of Telescope", but we're not using it as it doesn't come with an admin UI out of the box. Furthermore, configuring settings is a huge pain.

We are deploying our site straight from GitHub, in particular the `teddits-legacy` branch, which was forked from the `legacy` branch, i.e. legacy Telescope. There is a `teddits` branch, which was forked from the `master` branch, i.e. Nova. Bad ASCII art follows.

```
legacy -> ... -> master -> teddits        // Nova
  |
  |----------------------> teddits-legacy // legacy Telescope, we're using this
```

# Running Telescope locally

For development, first pull the `teddits-legacy` branch. Install [Meteor](https://www.meteor.com/install) on your system, and run `meteor` in the folder where you pulled `teddits-legacy`.

Once all the dependencies have been downloaded, you should have Meteor and MongoDB running on ports 3000 and 3001 respectively on your system, and you can launch the Telescope app at [http://localhost:3000](http://localhost:3000).

# Workflow

Here's how changes are (ideally) developed and deployed:

1. Create a branch from `teddits-legacy` on your system. Use a sensible name, e.g. `[your-initials]-[feature-name]`.
2. Make the changes and test it locally on your system.
3. Push the branch and submit a pull request.
4. We'll test the branch locally. If all goes well, the feature branch will be merged into `teddits-legacy`.
5. Someone will go to Heroku and deploy the updated `teddits-legacy` branch.

Automatic deploys are **not** enabled on Heroku.

# Administration

The main admin account is called `admin`, but other users can be admin as well. We'll minimise the number of admins as time goes by.

One quirk is that anyone can register for an account, but we have set it up such that the user must be "invited" (can be done in the admin UI) to be able to post and view posts.

# Backend

The Heroku account has access to the organisation's GitHub account, which allows Heroku to deploy from GitHub.

The current Heroku add-ons are mLab MongoDB and SendGrid (mail server).