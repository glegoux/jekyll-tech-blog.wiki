* For deployment on [Github pages](https://github.com/pages):

When you commit to the `main` branch, the website is automatically deployed. To force a new deployment, you can create an empty commit a the `main` branch, and push it:

```
git commit --allow-empty -m "Force deployment" && git push
```

See https://pages.github.com.

* For deployment on your own server or other web hosting:

See https://jekyllrb.com/docs/deployment.