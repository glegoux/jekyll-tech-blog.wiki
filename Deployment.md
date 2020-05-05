# Deployment

* For deployment on [Github pages](https://github.com/pages):

When you do a commit on `master` branch the website is automatically deployment. To force a new deployment you can create a empty commit a the `master` branch, and push it:

```
git commit --allow-empty -m "Force deployment" && git push
```

See https://pages.github.com.

* For deployment on your own server or other web hosting:

See https://jekyllrb.com/docs/deployment.