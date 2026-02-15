Convert thepopebot from using Anthropic's Claude API to Nvidia's Model API.

Requirements:
1. Replace Claude API integration in event_handler/claude/ directory with Nvidia Model API
2. Update the Docker Agent to use Nvidia API instead of Anthropic for the Pi coding agent
3. Update environment variable references from ANTHROPIC_API_KEY to NVIDIA_API_KEY
4. Update documentation to reflect the API change
5. Ensure chat functionality, tool calling, and job creation still work properly
6. Test that the conversion maintains all existing functionality

Key files to modify:
- event_handler/claude/index.js (API client)
- event_handler/claude/conversation.js (if needed)
- event_handler/claude/tools.js (tool definitions)
- entrypoint.sh (environment variable handling)
- Documentation files mentioning Anthropic/Claude
- Any Pi agent configuration for model selection

The new implementation should:
- Use Nvidia's API endpoints and authentication
- Maintain the same chat interface and tool calling capabilities
- Handle model selection appropriately for Nvidia's available models
- Update credential management to use NVIDIA_API_KEY instead of ANTHROPIC_API_KEY