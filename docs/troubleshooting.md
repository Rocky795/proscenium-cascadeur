# Troubleshooting Guide

## Connection Issues

### "Cannot connect to server"

**Symptoms**: Error when clicking **Connect**

**Solutions**:
1. Check your internet connection
2. Verify server URL is correct in **Settings**
3. Test the URL in your browser:
   ```
   https://api.animatica.ai/capabilities
   ```
4. If using self-hosted server, ensure it's running and accessible
5. Check firewall/network rules blocking the connection

### "Connection timeout"

**Symptoms**: Generation starts but times out after waiting

**Solutions**:
1. Try a shorter frame range (reduces generation time)
2. Lower quality preset (draft instead of high)
3. Check server status at [animatica.ai/status](https://animatica.ai/status)
4. Wait and retry (server may be temporarily busy)
5. Increase timeout in advanced settings

## Authentication Issues

### "Invalid auth token"

**Symptoms**: "Unauthorized" or "Invalid token" error

**Solutions**:
1. Sign out: **Proscenium → Sign Out**
2. Sign in again: **Proscenium → Connect**
3. Create a new [Animatica account](https://animatica.ai) if needed
4. Verify email is confirmed

### "Cannot sign in"

**Symptoms**: Sign-in dialog hangs or shows error

**Solutions**:
1. Check internet connection
2. Verify email is correct
3. Reset password at [animatica.ai](https://animatica.ai)
4. Try in a different Cascadeur session
5. Check firewall isn't blocking authentication

## Generation Issues

### "Quota exceeded"

**Symptoms**: Error 429, "quota_exceeded"

**Solutions**:
1. Wait for quota to reset (usually monthly)
2. Upgrade to paid plan at [animatica.ai/pricing](https://animatica.ai/pricing)
3. Use shorter frame ranges (uses fewer quota credits)
4. Lower quality preset (may use fewer credits)

### "Model not available"

**Symptoms**: "Cannot find model" or empty model dropdown

**Solutions**:
1. Click **Connect** to refresh available models
2. Check server status
3. Ensure MMCP server supports the model you're looking for
4. For self-hosted: verify server configuration

### Generation is very slow

**Symptoms**: Generation takes much longer than expected

**Solutions**:
1. Try a shorter frame range (longer animations take more time)
2. Lower quality preset:
   - `draft`: ~10-20 seconds
   - `standard`: ~30-60 seconds
   - `high`: ~60-120+ seconds
3. Check server isn't overloaded
4. Reduce animation complexity (fewer limbs, simpler motions)

### "Generation failed" (unknown error)

**Symptoms**: Generation completes but shows an error

**Solutions**:
1. Check Cascadeur console (Help → Show Console) for details
2. Try again with simpler prompt
3. Reduce frame range
4. Update Cascadeur to latest version
5. Report issue on [GitHub](https://github.com/Rocky795/proscenium-cascadeur/issues)

## Motion Quality Issues

### "Generated motion looks wrong"

**Symptoms**: Animation doesn't match description or looks unnatural

**Solutions**:
1. **Be more specific in prompt**:
   - Instead of: "Walk"
   - Try: "Walk forward slowly with confident posture"
2. **Add pose anchors** to guide key frames
3. **Try a different quality preset**
4. **Regenerate** with higher diffusion steps (High quality)
5. Try breaking into smaller segments

### "Motion doesn't match anchors"

**Symptoms**: Generated motion doesn't respect pose keyframes or effectors

**Solutions**:
1. Verify anchors are set correctly
2. Ensure they're within the generation frame range
3. Try fewer anchors (model works better with 2-3 key poses)
4. Regenerate with the anchors in place
5. Try more specific prompts around the anchor points

### "Animation has pops or jitter"

**Symptoms**: Unnatural joint rotations or frame-to-frame jitter

**Solutions**:
1. Enable **Post Processing** in settings
2. Regenerate with higher quality preset
3. Add smoothing in Cascadeur after accepting
4. Report to [GitHub Issues](https://github.com/Rocky795/proscenium-cascadeur/issues)

## Plugin Issues

### "Plugin doesn't appear in menu"

**Symptoms**: No **Proscenium** menu in Cascadeur

**Solutions**:
1. Verify extraction path:
   - Windows: `%AppData%/Cascadeur/scripts/proscenium_cascadeur/`
   - macOS: `~/Library/Application Support/Cascadeur/scripts/proscenium_cascadeur/`
   - Linux: `~/.config/Cascadeur/scripts/proscenium_cascadeur/`
2. Restart Cascadeur completely
3. Try **Scripts → Reload Scripts** if available
4. Check Cascadeur console for import errors
5. Verify `__init__.py` exists in plugin folder

### "ImportError: No module named 'requests'"

**Symptoms**: Console shows "requests module not found"

**Solutions**:
1. Install requests in Cascadeur's Python:
   ```bash
   # Find Cascadeur's Python executable
   /path/to/cascadeur/python -m pip install requests
   ```
2. Or install system-wide if Cascadeur uses system Python
3. Restart Cascadeur

### "Settings file corrupted"

**Symptoms**: Plugin won't start or settings are lost

**Solutions**:
1. Delete `cascadeur_ai_motion_config.json`
2. Restart Cascadeur (will recreate with defaults)
3. Reconfigure settings

## Getting Help

**Still stuck?**
- 💬 **Discord**: [Animatica Community](https://discord.com/invite/A8CrURBewz)
- 📝 **GitHub Issues**: [Report a bug](https://github.com/Rocky795/proscenium-cascadeur/issues)
- 📧 **Email**: Support at Animatica (from your account page)

**When reporting issues, include**:
- Cascadeur version
- Python version
- Error message (from console)
- Steps to reproduce
- Operating system
