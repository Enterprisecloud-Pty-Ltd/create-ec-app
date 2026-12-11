# Application tooling

## Commands

Run `npm install` for the initial scaffold and commit `package-lock.json`. Use `npm ci` thereafter.

```bash
npm run dev
npm run typecheck
npm run lint
npm run lint:fix
npm run check
npm run build
```

`check` runs typechecking and lint. `build` runs typechecking and creates the production Vite bundle. Run both in application CI.

npm 11 blocks dependency install scripts unless the package manifest approves them. This scaffold uses exact-version `allowScripts` entries for reviewed host or UI dependencies such as the SWA CLI credential-store binding and Kendo license activation. Review the new script before changing an approved package version; do not replace the pin with a blanket approval.

## Compiler and lint setup

The template baseline uses TypeScript 7.0.2, Oxlint 1.97.0, and the matching `oxlint-tsgolint` 7.0.2009 engine. The generator's Linux CI tracks the latest Node LTS and Current releases, plus Node 22. The October 2026 baseline is Node 24.21.0 LTS and Node 26.10.0 Current; the existing compatibility floor remains Node 22.14.

Keep Oxlint and `oxlint-tsgolint` pinned together. Oxlint 1.97.0 needs an engine of at least 7.0.2008, and both pins satisfy that requirement. The shadcn template uses `cn` 0.5.2 with `@shadcn/lint` 0.2.5 so the linter can use the project's class grammar without fallback warnings.

`typescript-native` aliases `typescript@7.0.2` and supplies the `tsc` command. `typescript` aliases Microsoft's `@typescript/typescript6@6.0.2` compatibility package for the JavaScript API used by Query's lint dependencies; its compiler command is `tsc6`. Keep the aliases until those dependencies support the native API. Verify with `npx tsc --version` and `npm ls typescript typescript-native`.

Oxlint retains React Hooks, Fast Refresh, React Compiler, and recommended TanStack Query rules, plus type-aware floating/misused promise checks. React Compiler, Query, and `@shadcn/lint` rules use the official plugins through Oxlint's JavaScript plugin bridge.

The design-system baseline rejects restyling imported UI components beyond layout, raw Tailwind palette colours, arbitrary Tailwind values, and dynamically constructed class names. Unknown Tailwind classes produce warnings while a project establishes any external stylesheet exceptions. Use component variants and theme tokens. Add a component variant in `src/components/ui` when the design needs an appearance that the component does not expose. Vendored `src/components/ui/**` and `src/hooks/use-mobile.ts` remain excluded from lint but are typechecked and bundled.

## Editor

Install the workspace recommendations: Oxc (`oxc.oxc-vscode`) and TypeScript Native Preview (`TypeScriptTeam.native-preview`, which also supports stable TypeScript 7). The supplied settings select `node_modules/typescript-native`, enable Oxc fixes on explicit saves, and disable duplicate ESLint diagnostics. Commit the supplied settings and recommendations; other personal VS Code files stay ignored.

## Upgrades and PCF

Read the maintained [create-ec-app tooling guide](https://github.com/Enterprisecloud-Pty-Ltd/create-ec-app/blob/main/docs/tooling.md) and use `$update-templates` in a checkout of that repository for shared template updates. The skill checks current official documentation and release metadata before changing versions. Update this app's `AGENTS.md` changelog when its tooling changes.

Upgrade the native compiler and type-aware engine as a supported pair, then run `check` and `build`. Updating shadcn dependencies alone does not refresh vendored components; refresh source and dependencies together in the generator.

PCF wrappers currently retain TypeScript 5.9 with Microsoft's `pcf-scripts`. Do not infer compatibility from a new TypeScript release: check the released PCF build tools and their loader support, then build both UI variants. Open the wrapper folder separately in VS Code to use its own compiler settings. Rebuild the webresource and regenerate its wrapper whenever shared source or CSS changes.

## 2026-12-11 dependency review

Updated the CLI and layered templates on the active main branch: Vitest/coverage 5.1.2, Oxlint 1.97.0 / engine 7.0.2009 (both exact pins), Query 5.108.7, Vite 8.4.2, Tailwind 4.3.5, Zustand 5.1.0, Power Apps SDK 1.6.1, SWA CLI 2.1.0, and Kendo Buttons/Popup 18.0.0 with Fluent theme 14.11.1. The shadcn 4.24.1 snapshot preserves the neutral theme and portal transforms, pins cn 0.5.2 and Recharts 3.11.3, and includes Shiki 4.6.1. The design-system linter is 0.2.5. See [Kendo releases](https://www.telerik.com/kendo-react-ui/components/changelogs/ui-for-react), [shadcn releases](https://ui.shadcn.com/docs/changelog), and [Vitest 5 migration](https://vitest.dev/guide/migration/).

The stable compiler alias is now `typescript-native`. [typescript-eslint 8.75.0 metadata](https://registry.npmjs.org/@typescript-eslint/typescript-estree/8.75.0) uses `@typescript/native` as an optional peer requiring a TypeScript 7.1 preview; that conflicts with stable 7.0.2 under the old alias. Keep the TypeScript 6.0.2 JavaScript API alias, and reconsider when the lint dependencies support stable native APIs. Verify clean installation, compiler dependency trees, editor settings, and all lint fixtures before removing the compatibility package.

PCF stays on Microsoft 1.51.1 / TypeScript 5.9.3: the [published build package](https://registry.npmjs.org/pcf-scripts/1.51.1) still peers TypeScript 4/5. Revisit on a released compatible Microsoft loader/toolchain and passing builds/lints of both wrappers. Semantic-release stays on 25.0.9 because [26.0.2 requires Node >=26.13](https://registry.npmjs.org/semantic-release/26.0.2), outside the current LTS release-runner policy. Revisit that major with an explicit Node/release-policy change.
