## **Name:** Matthew McGilvery
**Date:** June 18, 2026
**Topic:** Website Repository Cleanup Plan

# Website Repository Cleanup Plan

## Problem Statement

The `website` repository needs a safe maintenance pass that improves documentation, remote safety, repository visibility, and AI-cleanup readiness without changing app behavior.

## Analysis

The repository appears to be a Next.js and TypeScript website with local images, fonts, API routes, GitHub workflows, and a Bun lockfile. The first cleanup pass should not delete source files. It should document the current structure, identify large assets, check dependency health, and protect against accidental pushes to the wrong remote.

## Alternatives

### 1. Documentation-Only Cleanup

Create repository audit notes and structure maps.

**Pros:** Very safe and reviewable.  
**Cons:** Does not directly improve code or performance.

### 2. Remote Safety Cleanup

Disable accidental pushes to upstream.

**Pros:** Reduces operational risk.  
**Cons:** Does not change app quality.

### 3. Build and Dependency Audit

Run available scripts and capture failures.

**Pros:** Reveals real technical issues.  
**Cons:** May require follow-up fixes.

### 4. Asset Review

Inventory large image and font files.

**Pros:** Supports future performance cleanup.  
**Cons:** Does not compress or replace assets yet.

### 5. Full Refactor

Restructure pages, components, API routes, and assets.

**Pros:** Could improve long-term maintainability.  
**Cons:** Too risky for the first pass.

## Recommendation

Use Alternatives 1 through 4. Defer Alternative 5 until the current app behavior is confirmed.

## Recommendation More Developed

This repo is not visibly chaotic based on the map. The safe value is in creating maintenance visibility, protecting the remote setup, and identifying the next cleanup targets. A full refactor would be premature because source-level intent, current deployment target, and desired design direction are not yet confirmed.

## Implementation

- **Step 1:** Create a cleanup branch.
- **Step 2:** Generate a repository structure map.
- **Step 3:** Generate a large-file report.
- **Step 4:** Generate a possible-secret-pattern report.
- **Step 5:** Run available package checks.
- **Step 6:** Stage only documentation and safety changes.
- **Step 7:** Review `git diff --staged`.
- **Step 8:** Commit after review.

## Conclusion

The cleanup pass should make the repo easier to understand, safer to maintain, and ready for targeted AI-coded improvements.
