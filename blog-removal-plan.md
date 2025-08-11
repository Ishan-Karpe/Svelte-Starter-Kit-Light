# Blog Removal Plan

## Overview

Complete removal of blog functionality from CMS SvelteKit while preserving authentication and search systems.

## Analysis Summary

### Blog-Related Components Identified

1. **Blog Route Files:**

   - `src/routes/(marketing)/blog/` (entire directory)
   - `src/routes/(marketing)/blog/(posts)/` (all post directories)
   - `src/routes/(marketing)/blog/posts.ts` (blog configuration)
   - `src/routes/(marketing)/blog/rss.xml/+server.ts` (RSS feed)

2. **Navigation References:**

   - `src/routes/(marketing)/+layout.svelte` (navbar blog links)

3. **Homepage Features:**
   - `src/routes/(marketing)/+page.svelte` (blog feature card)

### Dependencies Analysis

- **Auth System**: ✅ Independent - no blog dependencies found
- **Search System**: ✅ Independent - indexes all prerendered pages, not blog-specific
- **Build Process**: ✅ No blog-specific build configuration

## Detailed Removal Plan

### Phase 1: Remove Blog Routes and Content

**Files to Delete:**

- `src/routes/(marketing)/blog/` (entire directory including all subdirectories)
  - `blog/+layout.ts`
  - `blog/+page.svelte`
  - `blog/posts.ts`
  - `blog/rss.xml/+server.ts`
  - `blog/(posts)/+layout.svelte`
  - `blog/(posts)/awesome_post/+page.svelte`
  - `blog/(posts)/example_blog_post/+page.svelte`

### Phase 2: Update Navigation Components

**Files to Modify:**

1. **`src/routes/(marketing)/+layout.svelte`**
   - Remove blog navigation links from desktop menu (lines 24, 64)
   - Remove blog footer link (line 92)
   - Update navigation structure

### Phase 3: Update Homepage

**Files to Modify:**

1. **`src/routes/(marketing)/+page.svelte`**
   - Remove "Blog" feature card from features array (lines 55-63)
   - Reindex remaining feature cards if needed

### Phase 4: Configuration Updates

**Files to Review:**

1. **`src/lib/build_index.ts`**

   - ✅ No changes needed - search indexing is generic
   - Comment on line 53 mentions "Blog search indexing error" but function is generic

2. **`src/routes/(marketing)/sitemap.xml/+server.ts`**

   - ✅ No changes needed - automatically excludes deleted routes

3. **`vite.config.js`** and other build configs
   - ✅ No blog-specific configuration detected

### Phase 5: Documentation Updates

**Files to Update:**

1. **`CLAUDE.md`**

   - Remove blog-related documentation references
   - Update architecture overview section
   - Remove "Blog Engine" section

2. **`README.md`** (if exists)
   - Remove blog-related documentation

## Preservation Requirements

### Auth System (✅ PRESERVE)

- All auth routes in `src/routes/(marketing)/auth/` and `src/routes/(marketing)/login/`
- Authentication hooks in `src/hooks.server.ts`
- Auth-related libraries and dependencies
- User profile and account management in `src/routes/(admin)/`

### Search System (✅ PRESERVE)

- Search routes in `src/routes/(marketing)/search/`
- Search indexing in `src/lib/build_index.ts`
- Search functionality is generic and will continue to work with remaining pages
- Search icon in navigation

### Other Functionality (✅ PRESERVE)

- Contact form functionality
- User dashboard and settings
- Email system
- Database configurations
- All styling and UI components

## Risk Assessment

- **Low Risk**: Blog system appears to be self-contained
- **No Breaking Changes**: Auth and search systems are independent
- **Navigation Impact**: Minor UI updates needed for navigation menus
- **SEO Impact**: RSS feed removal, blog URLs will 404

## Implementation Notes

- Execute deletions in Phase 1 first to avoid broken imports
- Test navigation and homepage after Phase 2-3 modifications
- Run build and tests after completion to verify no broken references
- Consider adding redirect rules for old blog URLs if SEO is a concern

## Verification Steps

1. Run `npm run build` to ensure no build errors
2. Run `npm run check` for TypeScript validation
3. Test navigation menus work correctly
4. Verify search functionality still works
5. Verify auth flow remains intact
6. Test homepage loads without blog feature card
