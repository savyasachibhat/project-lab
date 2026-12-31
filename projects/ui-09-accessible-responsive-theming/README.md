# Accessible, Responsive, Themed Admin Portal

A rebuild of the Project 2 admin portal with real accessibility, responsive-layout, and dark/light
theming work — audited with axe-core and Lighthouse, with recorded before/after numbers (3 moderate
axe violations → 0, Lighthouse accessibility 96 → 100). Below 768px the sidebar collapses into a
hamburger menu. Also carries a Playwright E2E + axe-core test suite and GitHub Actions CI.

**Stack:** Angular, axe-core, Playwright, GitHub Actions

**Repo:** https://github.com/savyasachibhat/ui-responsive-theming

![screenshot](screenshot.png)

*(Screenshot taken at a 480px mobile viewport to show the responsive hamburger menu and dark-mode
toggle together.)*
