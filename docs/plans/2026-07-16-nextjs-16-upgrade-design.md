# Next.js 16 Upgrade Design Document

**Date:** 2026-07-16  
**Author:** Claude Code  
**Status:** Design Approved

## Overview

Upgrade the personal website project from Next.js 15.5.0 to Next.js 16.2.10 with React 19 stable, while explicitly avoiding Turbopack due to compatibility concerns. This upgrade will be performed gradually to ensure stability and easy rollback if needed.

## Requirements

**Primary Goals:**
- Upgrade to Next.js 16.2.10 for new features and performance improvements
- Upgrade React from 19.0.0-rc.1 to React 19 stable
- Maintain current functionality without breaking changes
- Avoid Turbopack due to compatibility concerns
- Update all outdated dependencies (comprehensive upgrade)

**Success Criteria:**
- All content types (Blog, Snippet, Project, Author) process correctly
- Development and production builds work without errors
- No functionality regression in existing features
- Performance metrics maintained or improved
- Security headers and configurations remain intact

## Architecture

### Current State
- **Next.js:** 15.5.0
- **React:** 19.0.0-rc.1
- **React DOM:** 19.0.0-rc.1
- **Bundler:** Webpack (default)
- **Content Management:** Contentlayer2 with MDX

### Target State
- **Next.js:** 16.2.10
- **React:** 19.0.0 (stable)
- **React DOM:** 19.0.0 (stable)
- **Bundler:** Webpack (explicitly configured)
- **Content Management:** Contentlayer2 (verified compatible)

## Implementation Phases

### Phase 1: Core Next.js & React Upgrade

**Dependencies to Update:**
```json
{
  "next": "15.5.0 → 16.2.10",
  "react": "19.0.0-rc.1 → 19.0.0",
  "react-dom": "19.0.0-rc.1 → 19.0.0"
}
```

**Configuration Changes:**
- Explicitly disable Turbopack in next.config.ts
- Ensure webpack configuration remains intact
- Update any deprecated Next.js APIs
- Verify custom webpack rules (SVG handling) still work

**Testing Focus:**
- Development server startup and hot reload
- Production build process
- Routing functionality
- Static generation for all content

**Rollback Plan:**
- Create backup branch before starting
- Document current working state
- Keep previous versions in comments

### Phase 2: Related Dependencies Upgrade

**Target Dependencies:**
- `next-contentlayer2` - Next.js 16 compatibility check
- `contentlayer2` - MDX processing verification
- `@next/bundle-analyzer` - compatibility verification
- Related React ecosystem packages

**Critical Testing Areas:**
- Contentlayer MDX → JSON generation pipeline
- Tag counting functionality (json/tag-data.json)
- Search index generation (search.json)
- Remark/Rehype plugin compatibility
- All content types processing:
  - Blog posts (blog/**/*.mdx)
  - Snippets (snippet/**/*.mdx)
  - Projects (project/**/*.mdx)
  - Authors (authors/**/*.mdx)

**Update Strategy:**
- Check each dependency's Next.js 16 compatibility
- Update to latest compatible versions
- Test each dependency upgrade individually
- Monitor for any MDX processing errors

### Phase 3: Remaining Dependencies Upgrade

**Target Categories:**

1. **UI Libraries:**
   - Radix UI components (@radix-ui/*)
   - Headless UI (@headlessui/react)
   - Tailwind CSS v4 compatibility

2. **Development Tools:**
   - Biome (linting/formatting)
   - TypeScript
   - Build tools

3. **Utility Libraries:**
   - SWR (data fetching)
   - Date/time utilities
   - Other helper libraries

4. **Database & ORM:**
   - Drizzle ORM
   - PostgreSQL client
   - Related database utilities

**Testing Approach:**
- Group updates by category
- Test after each category
- Run Biome checks
- Verify database operations
- Monitor build performance

### Phase 4: Turbopack Exclusion Configuration

**Configuration Changes:**

In `next.config.ts`:
```typescript
export default {
  // existing config...
  experimental: {
    turbo: undefined // Explicitly disable Turbopack
  }
}
```

**Environment Variables:**
- Ensure no Turbopack-related environment variables
- Verify package.json scripts don't enable Turbopack
- Check for any Turbopack-specific configurations

**Verification Steps:**
1. Run development server and check logs for webpack usage
2. Verify build output mentions webpack, not Turbopack
3. Test hot reload functionality
4. Monitor build performance

### Phase 5: Comprehensive Testing & Verification

**Testing Categories:**

1. **Build & Development:**
   - Development server startup and hot reload
   - Production build process (`pnpm run build`)
   - Static generation for all content
   - Bundle analysis

2. **Content Management:**
   - MDX processing and rendering
   - Tag generation and counting
   - Search index creation
   - All content types functionality
   - Contentlayer pipeline integration

3. **Core Functionality:**
   - App Router routing
   - Dynamic routes ([...slug])
   - Static pages and layouts
   - Database operations (views, reactions)
   - Drizzle ORM functionality

4. **UI & Interactions:**
   - Theme switching (light/dark/system)
   - Search functionality (Kbar)
   - Comments system (Giscus)
   - Analytics (Umami)
   - All UI components
   - Header/navigation
   - Footer components

5. **Performance & Security:**
   - Build performance comparison
   - Security headers verification
   - Image optimization
   - CSS generation
   - Bundle size analysis

## Error Handling & Rollback

**Problem Identification:**
- Keep detailed logs of each upgrade step
- Document any warnings or errors encountered
- Note any deprecation warnings
- Monitor console errors during development

**Rollback Triggers:**
- Build failures that can't be resolved within reasonable time
- Broken content processing (MDX → JSON pipeline)
- Database connection or query issues
- Critical UI components not functioning
- Security headers not being applied

**Rollback Process:**
1. Revert to backup branch
2. Restore previous package.json versions
3. Clear node_modules and reinstall dependencies
4. Verify functionality restored
5. Document the issue for future investigation
6. Consider alternative upgrade strategies

**Debugging Approach:**
- Isolate issues by testing components individually
- Use Next.js built-in error reporting
- Check browser console for client-side errors
- Monitor terminal logs for build/runtime errors
- Use Next.js debug mode if needed
- Check Contentlayer generation logs

## Deployment Considerations

**Pre-Deployment Checklist:**
- [ ] All tests passing in development environment
- [ ] No console errors or warnings
- [ ] Performance metrics acceptable
- [ ] Security headers verified and working
- [ ] Database operations tested and working
- [ ] Content generation successful
- [ ] Build process completes without errors

**Deployment Strategy:**
1. Test in staging environment first (if available)
2. Monitor production deployment closely
3. Have rollback plan ready
4. Consider gradual rollout if possible
5. Monitor for any issues in production

**Post-Deployment Monitoring:**
- Check for runtime errors
- Monitor build performance
- Verify all content is rendering
- Test key user interactions
- Monitor database query performance

## Risks & Mitigation

**High Risk Areas:**
- Contentlayer2 compatibility with Next.js 16
- MDX processing pipeline integrity
- Custom webpack configuration
- Database operations with updated dependencies

**Mitigation Strategies:**
- Gradual upgrade approach with testing at each phase
- Comprehensive backup and rollback plan
- Extensive testing of content processing
- Verification of all critical functionality

## Timeline Estimate

- Phase 1 (Core Upgrade): 1-2 hours
- Phase 2 (Related Dependencies): 2-3 hours
- Phase 3 (Remaining Dependencies): 3-4 hours
- Phase 4 (Turbopack Configuration): 1 hour
- Phase 5 (Testing & Verification): 2-3 hours

**Total Estimated Time:** 9-13 hours

## Success Metrics

- Upgrade completed without breaking changes
- All content types process correctly
- Development and production builds work
- No performance regression
- Security configurations intact
- Turbopack successfully excluded