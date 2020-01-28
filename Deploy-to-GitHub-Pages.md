# Deploy to GitHub Pages
This project is designed to automatically deploy to GitHub Pages, so you can use it Out of the Box.

But if you want to **use custom domain**(`your-domain.com`) or **deploy to `username/username.github.io`**, you have to change base path from `/username/` to `/`.

## How to change Base Path
### 1. Fix `favicon.ico` Path in `nuxt.config.ts`
Fix [those lines](https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/nuxt.config.ts#L41-L46) like this.
```diff
 33:    link: [
 34:      {
 35:       rel: 'icon',
 36:        type: 'image/x-icon',
-37:        /**
-38:         * Replace base path with GITHUB_REPOSITORY("user/project") for Github Pages.
-39:         * See: https://nuxtjs.org/faq/github-pages/
-40:         */
-41:        href: environments.GITHUB_REPOSITORY
-42:          ? environments.GITHUB_REPOSITORY.replace(
-43:              /^.+\/(.+)/,
-44:              '/$1/favicon.ico'
-45:            )
-46:          : '/favicon.ico'
+37:        href: '/favicon.ico'
 47:      }
 48:    ]
```
### 2. Remove `router.base` setting in `nuxt.config.ts`
Remove [those lines](https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/nuxt.config.ts#L50-L58) to use default.
```diff
-50:  router: {
-51:    /**
-52:     * Replace base path with GITHUB_REPOSITORY("user/project") for Github Pages.
-53:     * See: https://nuxtjs.org/faq/github-pages/
-54:     */
-55:    base: environments.GITHUB_REPOSITORY
-56:      ? environments.GITHUB_REPOSITORY.replace(/^.+\/(.+)/, '/$1/')
-57:      : '/'
-58:  },
```
### 3. Remove unused `environments.GITHUB_REPOSITORY` property (optional)
Delete `GITHUB_REPOSITORY` property from `EnvironmentVariables` define, `environments` implement, and test.

https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/plugins/environments.ts#L8-L15
```diff
  6:export type EnvironmentVariables = {
  7:  NODE_ENV: string
- 8:  /** The owner and repository name. (optional)
- 9:   * @description This value is set automatically by the GitHub Actions.
-10:   * DO NOT set manually.
-11:   * @default ''
-12:   * @example 'octocat/Hello-World'
-13:   * @see https://help.github.com/en/actions/automating-your-workflow-with-github-actions/using-environment-variables
-14:   */
-15:  GITHUB_REPOSITORY: string
 16:}
```

https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/plugins/environments.ts#L21
```diff
 19:export const environments: EnvironmentVariables = {
-20:  NODE_ENV: process.env.NODE_ENV!,
-21:  GITHUB_REPOSITORY: process.env.GITHUB_REPOSITORY || ''
+20:  NODE_ENV: process.env.NODE_ENV!
 22:}
```

https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/test/plugins/environments.test.ts#L28-L44
```diff
 28:  describe('environments', () => {
 29:    test('eqauls process.env value', () => {
 30:      // Arrange
 31:      const nodeEnvString = random(10)
-32:      const githubRepositoryString = `${random(5)}/${random(5)}`
 33:      process.env.NODE_ENV = nodeEnvString
-34:      process.env.GITHUB_REPOSITORY = githubRepositoryString
 35:
 36:      // Act
 37:      const env = require('~/plugins/environments')
 38:        .environments as EnvironmentVariables
 39:
 40:      // Assert
 41:      expect(env.NODE_ENV).toBe(nodeEnvString)
-42:      expect(env.GITHUB_REPOSITORY).toBe(githubRepositoryString)
 43:    })
 44:  })
```

https://github.com/nogic1008/nuxt-ts-template/blob/v1.0.2/test/plugins/environments.test.ts#L88-L105
```diff
  88:    test('calls inject()', () => {
  89:      // Arrange
  90:      const envObject: EnvironmentVariables = {
- 91:        NODE_ENV: random(10),
- 92:        GITHUB_REPOSITORY: `${random(5)}/${random(5)}`
+ 91:        NODE_ENV: random(10)
  93:      }
  94:      const inject = jest.fn()
  95:
  96:      // Act
  97:      process.env.NODE_ENV = envObject.NODE_ENV
- 98:      process.env.GITHUB_REPOSITORY = envObject.GITHUB_REPOSITORY
  99:      require('~/plugins/environments').default({} as Context, inject)
 100:
 101:      // Assert
 102:      expect(inject.mock.calls.length).toBe(1)
 103:      expect(inject.mock.calls[0]).toContain('environments')
 104:      expect(inject.mock.calls[0]).toContainEqual(envObject)
 105:    })
```
## Ref
- https://nuxtjs.org/faq/github-pages