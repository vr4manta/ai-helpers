---
description: Create Jira issues (story, epic, feature, task, bug) with proper formatting
argument-hint: <type> [project-key] <summary> [--component <name>] [--version <version>] [--parent <key>]
---

## Name
jira:update_prs

## Synopsis
```
/jira:update_prs
```

# Update Jira Stories with Merged PR Comments

You are tasked with updating Jira stories for the current user's active sprint when their linked GitHub pull requests have been merged.

## Prerequisites

Before running this command, ensure:
- A Jira MCP server is configured and available (tools will be prefixed with `mcp__jira__`)
- A GitHub MCP server is configured and available (tools will be prefixed with `mcp__github__`)

## Task Instructions

When this command is invoked, you MUST:

1. **Prompt for Project Key**: Ask the user for their Jira project key (e.g., "PROJ", "ENG", "SPLAT", etc.)

2. **Find Active Sprint Stories**:
   - Use `mcp__jira__jira_search` to search for issues assigned to the current user in active sprints
   - Use JQL query: `project = {PROJECT_KEY} AND assignee = currentUser() AND sprint in openSprints()`
   - Set `limit` to 50 to handle larger backlogs efficiently
   - **NOTE**: The initial search returns basic issue data, but NOT remote links

3. **Get Full Issue Details**:
   - For each issue returned from the search, use `mcp__jira__jira_get_issue` with:
     - `issue_key`: The issue key (e.g., "SPLAT-2503")
     - `fields`: Request `description,comment` to minimize data transfer
   - **EFFICIENCY TIP**: Make these calls in parallel (multiple tool calls in one message) to save time

4. **Fetch Remote Links (CRITICAL - Most PRs are stored here)**:
   - **IMPORTANT DISCOVERY**: The Jira MCP `jira_get_issue` tool does NOT return remote links when requesting specific fields
   - You MUST use `WebFetch` to access the Jira REST API endpoint directly for each issue:
     - Endpoint: `https://issues.redhat.com/rest/api/2/issue/{ISSUE_KEY}/remotelink`
     - Replace `{ISSUE_KEY}` with the actual issue key (e.g., "SPLAT-2503")
     - Use prompt: "Extract and return all GitHub PR URLs from the remote links in this response"
   - Remote links appear as an array of objects, each containing:
     - `object.url`: The URL of the remote link (e.g., GitHub PR URL)
     - `object.title`: The title/label of the link
   - **IMPORTANT - THROTTLING REQUIRED**: WebFetch calls MUST be made sequentially (one at a time) with 1-second delays between each request to avoid network restrictions
     - Use `Bash` tool with `sleep 1` command between each WebFetch call
     - Process issues one by one in a loop
   - **NOTE**: ~85% of PR links are stored in remote links, making this the most critical step

5. **Extract GitHub PR Links (Use Task Agent)**:
   - **EFFICIENCY**: Use a Task agent with `subagent_type=general-purpose` to extract PR links from ALL sources
   - The agent should search THREE locations for each issue:
     - **Remote Links/Web Links**: URLs fetched from WebFetch in step 4 (MOST COMMON - ~85% of PRs)
     - **Issue Description**: Search for GitHub PR URLs in the description text
     - **Comments**: Search all comments for GitHub PR URLs
   - Use regex pattern: `https://github\.com/[^/]+/[^/]+/pull/\d+`
   - Return a structured JSON with issue keys and their associated PR URLs
   - Note issues that mention PRs without providing URLs (for reporting)
   - **IMPORTANT**: Remote links from step 4 are the primary location where PRs are stored

6. **Check PR Merge Status (Batch Processing)**:
   - For each PR URL found:
     - Parse owner, repo, and pull number from URL
     - Use `mcp__github__pull_request_read` with `method=get` to get PR details
     - Check that `merged` field is `true` (not just `state=closed`)
     - **IMPORTANT**: PRs can be closed without being merged - only process truly merged PRs

7. **Check for Existing Comments (Smart Filtering)**:
   - For each merged PR, check if a comment already exists on the Jira issue
   - Search existing comments for:
     - The PR URL
     - The PR number (e.g., "#1772")
     - Keywords: "merged" + PR number combination
   - Skip adding a comment if one already exists to avoid duplicates

8. **Add Comment if Missing**:
   - Only add a comment if:
     - The PR was merged (not just closed)
     - No existing comment mentions this PR being merged
   - Use `mcp__jira__jira_add_comment` to add the comment
   - Use this format:
     ```
     GitHub PR #{pr_number} has been merged: {pr_url}
     Merged by: {merged_by_login}
     Merged at: {merged_at}
     ```

## Implementation Requirements

- **Use MCP Servers for All Operations**: All Jira and GitHub interactions should use the available MCP server tools
  - **Exception**: Remote links must be fetched via `WebFetch` tool as the Jira MCP tool doesn't return them when requesting specific fields
  - Use WebFetch to access: `https://issues.redhat.com/rest/api/2/issue/{ISSUE_KEY}/remotelink`
- **Use TodoWrite for Progress Tracking**: Create a todo list with these tasks:
  1. Prompt user for Jira project key
  2. Find active sprint stories for current user
  3. Get full issue details (description and comments)
  4. Fetch remote links via WebFetch for all issues
  5. Extract GitHub PR links from all sources (remote links, description, comments)
  6. Check if PRs have been merged
  7. Add comments to stories for merged PRs
  8. Report summary of updates
- **Handle Authentication**: Authentication is handled by MCP server configurations
- **Provide Clear Progress Updates**: Update todo status as you progress
- **Handle Errors Gracefully**:
  - Handle PRs that don't exist or are inaccessible
  - Handle API rate limits
  - Handle network issues
  - Handle MCP tools not available
- **Report Comprehensive Summary** at the end showing:
  - Number of stories checked
  - Number of PR links found (breakdown by source: remote links, description, comments)
  - Number of PRs merged
  - Number of comments added
  - Issues that mention PRs without providing URLs (recommend adding links)
  - PRs that were closed but not merged (distinguish from merged)

## Expected MCP Tools

**Jira MCP server** provides:
- `mcp__jira__jira_search` - Search for issues using JQL
- `mcp__jira__jira_get_issue` - Get full issue details (use sparingly for efficiency)
- `mcp__jira__jira_add_comment` - Add comments to issues

**GitHub MCP server** provides:
- `mcp__github__pull_request_read` - Get pull request details
  - Required parameters: `method`, `owner`, `repo`, `pullNumber`
  - Method should be `get` for basic PR details
  - Response includes: `merged`, `merged_at`, `merged_by`, `state`, `closed_at`, etc.

## Performance Tips

1. **Minimize API Calls**:
   - Fetch all issue details in parallel: Make multiple `jira_get_issue` calls in ONE message
   - Request only needed fields: `description,comment`
   - **Fetch remote links sequentially**: Make WebFetch calls ONE AT A TIME with 1-second delays between each (required to avoid network restrictions)
   - Use Task agent to process all PR extractions in parallel
   - Only call GitHub API for unique PRs (deduplicate if same PR appears in multiple issues)

2. **Smart Filtering**:
   - Prioritize checking remote links FIRST (most common location for PR URLs)
   - Check PR merge status before checking existing comments
   - Only process merged PRs (not closed PRs)
   - Skip issues with no remote links, description, or comments

3. **Date Handling**:
   - Parse dates correctly: `merged_at` is in ISO 8601 format (e.g., "2025-07-26T00:16:10Z")
   - Handle timezone conversions if needed

## Common Issues and Solutions

**Issue**: Remote links not appearing in `jira_get_issue` response
- **Solution**: **CRITICAL DISCOVERY** - The Jira MCP `jira_get_issue` tool does NOT return remote links when requesting specific fields. You MUST use WebFetch to access `/rest/api/2/issue/{ISSUE_KEY}/remotelink` directly. This is not a bug - it's how the Jira API works when fields are specified.

**Issue**: How do remote links appear in Jira REST API responses?
- **Solution**: Remote links are returned as an array from the `/rest/api/2/issue/{ISSUE_KEY}/remotelink` endpoint. Each object contains:
  - `object.url`: The URL of the remote link (e.g., GitHub PR URL)
  - `object.title`: The title/label of the link
  - `relationship`: Optional relationship description
  - Example structure: `[{"object": {"url": "https://github.com/...", "title": "PR #123"}}]`

**Issue**: Which Jira URL should I use for remote links?
- **Solution**: Use `https://issues.redhat.com` for Red Hat Jira instances. For other instances, use the appropriate base URL (often visible in issue keys or user's Jira workspace URL).

**Issue**: Many issues mention PRs but don't include URLs
- **Solution**: Report these in the summary and recommend users add PR links as web links in Jira

**Issue**: PR is closed but not merged
- **Solution**: Check the `merged` field, not just `state=closed`. Report closed-but-not-merged PRs separately

**Issue**: Enhancement PRs vs code PRs
- **Solution**: Treat all PRs the same way - check if merged

**Issue**: Comments already exist
- **Solution**: Search existing comments for PR URL or "#<number>" before adding

**Issue**: No active sprint found
- **Solution**: Inform user and exit gracefully

**Issue**: WebFetch fails with network restrictions or "Unable to verify domain" errors
- **Solution**: This occurs when multiple parallel WebFetch requests are made too quickly. The command now uses throttled sequential requests with 1-second delays between each WebFetch call. Always use the Bash `sleep 2` command between WebFetch calls to avoid this issue.
