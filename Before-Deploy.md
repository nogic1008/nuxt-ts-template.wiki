# Before Deploy
This project is designed to automatically deploy to [GitHub Pages](https://pages.github.com/), so base path is set `/${repositoryName}/`.

If you want to deploy to other like `/` or `/app/`, you have to change it.

## How to change Base Path
Fix [Build step](https://github.com/nogic1008/nuxt-ts-template/blob/master/.github/workflows/nodejs.yml#L41-42) command to use your base path.

```yaml
    - name: Build
      run: npm run generate
      env:
        BASE_PATH: "/app/"
```

or remove `BASE_PATH` if you use `/` path

```yaml
    - name: Build
      run: npm run generate
```
