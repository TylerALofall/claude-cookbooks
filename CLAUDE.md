# CLAUDE.md - AI Assistant Guide for Claude Cookbooks

## Project Overview

**Claude Cookbooks** is Anthropic's official repository of code examples and guides for building with Claude. It provides copy-able code snippets, Jupyter notebooks, and integration examples that developers can easily integrate into their own projects.

- **Repository**: https://github.com/anthropics/anthropic-cookbook
- **Primary Language**: Python (3.11+)
- **Format**: Jupyter notebooks (.ipynb) with supporting Python scripts
- **Target Audience**: Developers learning to build with Claude API
- **License**: MIT

## Repository Structure

```
claude-cookbooks/
├── .claude/                        # Claude Code configuration
│   ├── commands/                   # Slash commands for reviews
│   │   ├── link-review.md          # Validate links
│   │   ├── model-check.md          # Check model usage
│   │   └── notebook-review.md      # Review notebooks
│   └── skills/                     # Custom skills
├── .github/workflows/              # CI/CD automation
│   ├── claude-notebook-review.yml  # AI notebook review
│   ├── claude-link-review.yml      # AI link validation
│   ├── claude-model-check.yml      # AI model validation
│   ├── lint-format.yml             # Ruff linting/formatting
│   ├── links.yml                   # Lychee link checker
│   └── notebook-quality.yml        # Notebook validation
├── capabilities/                   # Core Claude capabilities
│   ├── classification/             # Text & data classification
│   ├── contextual-embeddings/      # Embedding techniques
│   ├── retrieval_augmented_generation/  # RAG examples
│   ├── summarization/              # Text summarization
│   └── text_to_sql/                # Natural language to SQL
├── claude_agent_sdk/               # Agent SDK examples
│   ├── chief_of_staff_agent/       # Executive assistant agent
│   ├── research_agent/             # Research agent
│   └── observability_agent/        # Monitoring agent
├── coding/                         # Code generation examples
├── extended_thinking/              # Extended thinking feature
├── finetuning/                     # Fine-tuning examples
├── multimodal/                     # Vision & multimodal
├── patterns/                       # Design patterns
│   └── agents/                     # Agent orchestration
├── skills/                         # Skills API examples
│   ├── notebooks/                  # Skills tutorials
│   ├── sample_data/                # Example datasets
│   └── CLAUDE.md                   # Skills-specific guide
├── third_party/                    # Third-party integrations
│   ├── Pinecone/                   # Vector database
│   ├── MongoDB/                    # Document database
│   ├── LlamaIndex/                 # LlamaIndex integration
│   ├── ElevenLabs/                 # Text-to-speech
│   ├── Deepgram/                   # Speech-to-text
│   ├── VoyageAI/                   # Embeddings
│   ├── Wikipedia/                  # Wikipedia search
│   └── WolframAlpha/               # Computational engine
├── tool_use/                       # Tool use & function calling
├── scripts/                        # Validation & helper scripts
│   └── validate_notebooks.py       # Notebook structure checker
├── .env.example                    # Environment variable template
├── .pre-commit-config.yaml         # Pre-commit hooks
├── pyproject.toml                  # Python project config
├── uv.lock                         # Locked dependencies
├── Makefile                        # Common development tasks
├── CONTRIBUTING.md                 # Contribution guidelines
└── README.md                       # Main documentation
```

## Quick Start for AI Assistants

### Essential Commands

```bash
# Install dependencies
uv sync --all-extras

# Install pre-commit hooks
uv run pre-commit install

# Setup API key
cp .env.example .env
# Edit .env and add ANTHROPIC_API_KEY

# Format & lint code
make fix          # Auto-fix all issues
make check        # Check without modifying

# Validate notebooks
uv run python scripts/validate_notebooks.py path/to/notebook.ipynb

# Run slash commands (in Claude Code)
/notebook-review <files>
/model-check
/link-review <files>
```

### Environment Setup

**Required:**
- Python 3.11 or 3.12 (not 3.13)
- `uv` package manager (recommended) or pip
- ANTHROPIC_API_KEY in `.env` file

**Installation:**
```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh
# Or: brew install uv

# Clone and setup
git clone https://github.com/anthropics/anthropic-cookbook.git
cd anthropic-cookbook
uv sync --all-extras
uv run pre-commit install
cp .env.example .env  # Then add your API key
```

## Development Workflow

### Git Branch Strategy

1. **Branch Naming**: `<username>/<feature-description>`
   - Example: `alice/add-rag-example`

2. **Conventional Commits**: Use semantic commit messages
   ```
   feat(skills): add text-to-sql notebook
   fix(api): use environment variable for API key
   docs(readme): update installation instructions
   refactor(tool_use): simplify error handling
   test(validation): add notebook structure tests
   chore(deps): update anthropic SDK to 0.71.0
   ci(workflows): add model validation check
   ```

3. **Commit Flow**:
   - Keep commits atomic (one logical change per commit)
   - Write clear, descriptive commit messages
   - Reference issues when applicable (#123)

4. **Push Strategy**:
   ```bash
   # Always push with -u on first push
   git push -u origin <branch-name>

   # For Claude branches, MUST start with 'claude/' and end with session ID
   # Example: claude/claude-md-mi5gnlmif2fe81a8-018LVnRhD2Cro37cmYVNGZea
   ```

### Pre-commit Workflow

Pre-commit hooks run automatically before each commit:

1. **Ruff Format**: Formats code according to project style
2. **Ruff Lint**: Checks for code quality issues with auto-fix
3. **Notebook Validation**: Validates notebook structure

**If a hook fails:**
```bash
# Hooks auto-fix most issues, then you need to re-stage
git add .
git commit -m "your message"

# Or manually fix issues
make fix
git add .
git commit -m "your message"
```

## Code Quality Standards

### Notebook Validation Stack

1. **[nbconvert](https://nbconvert.readthedocs.io/)**: Executes notebooks for testing
2. **[ruff](https://docs.astral.sh/ruff/)**: Fast Python linter/formatter with Jupyter support
3. **Claude AI Review**: Intelligent review via GitHub Actions

**Note**: Notebook outputs ARE committed to show expected results to users.

### Quality Checklist

Before committing notebooks:
- [ ] Restart kernel and run all cells top-to-bottom
- [ ] No error outputs in cells
- [ ] No empty cells
- [ ] Uses environment variables for API keys
- [ ] Uses current Claude models (check with `/model-check`)
- [ ] Minimal token usage for examples
- [ ] Clear explanations in markdown cells
- [ ] Follows naming conventions
- [ ] Links are valid (check with `/link-review`)

### Ruff Configuration

From `pyproject.toml`:
- Line length: 100 characters
- Target: Python 3.11+
- Format: Double quotes, spaces, auto line endings
- Notebooks: More lenient rules (allows mid-file imports, redefinitions)

**Key Ignores for Notebooks:**
- E402: Imports mid-file (common in notebooks)
- F811: Redefinitions (teaching progression)
- N803/N806: Lowercase naming (API responses)

## Claude Model Usage

### Current Models (as of January 2025)

**Always use current models:**
- **Latest Haiku**: `claude-haiku-4-5-20251001` (Haiku 4.5)
- **Latest Sonnet**: `claude-sonnet-4-5-20250929` (Sonnet 4.5)
- Check current models: https://docs.claude.com/en/docs/about-claude/models/overview

**Best Practices:**
- Use model aliases when available for better maintainability
- Document model choice in comments
- Prefer Haiku for cost-effective examples
- Use environment variables for model selection

**Validation:**
- CI automatically validates model usage via `/model-check`
- Update `.env.example` when changing default models

## Notebook Development Guidelines

### Structure

**Standard Notebook Layout:**
1. Title and overview (markdown)
2. Prerequisites and setup instructions
3. Import cells with clear comments
4. Step-by-step examples with explanations
5. Error handling demonstrations
6. Summary and next steps

**Example Setup Cell:**
```python
import os
from anthropic import Anthropic

# Initialize client
client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

# Use current model
model = "claude-haiku-4-5-20251001"
```

### Best Practices

1. **API Keys**: ALWAYS use environment variables
   ```python
   # ✅ Correct
   api_key = os.environ.get("ANTHROPIC_API_KEY")

   # ❌ Wrong - Never hardcode
   api_key = "sk-ant-api03-..."
   ```

2. **Token Management**: Keep examples minimal
   ```python
   # Use small max_tokens for demonstrations
   response = client.messages.create(
       model=model,
       max_tokens=100,  # Minimal for examples
       messages=[...]
   )
   ```

3. **Error Handling**: Show both success and failure cases
   ```python
   try:
       response = client.messages.create(...)
   except anthropic.APIError as e:
       print(f"API error: {e}")
   ```

4. **Documentation**:
   - One concept per notebook
   - Clear markdown explanations before code
   - Include expected outputs as markdown cells
   - Show practical use cases

5. **Data Files**:
   - Keep sample data files small (<100KB)
   - Use realistic but minimal datasets
   - Store in subdirectory (e.g., `sample_data/`)
   - Include in git for reproducibility

### Skills-Specific Guidelines

For Skills API notebooks (in `skills/` directory):

**Beta API Requirements:**
```python
# Use beta namespace
response = client.beta.messages.create(
    betas=["code-execution-2025-08-25", "files-api-2025-04-14", "skills-2025-10-02"],
    container={"skills": [{"type": "builtin", "name": "xlsx"}]},
    tools=[{"type": "code_execution_20250825"}],  # REQUIRED
    model=model,
    messages=[...]
)
```

**File Download:**
```python
# Extract file IDs from response
file_ids = extract_file_ids(response)

# Download files
for file_id in file_ids:
    content = client.beta.files.download(file_id)  # Returns BinaryAPIResponse
    with open(output_path, 'wb') as f:
        f.write(content.read())  # Use .read(), not .content
```

**Important Gotchas:**
- Skills generation takes 1-2 minutes (set expectations)
- Use `client.beta.*` namespace, not `client.*`
- File metadata uses `size_bytes` not `size`
- Always include code_execution tool
- See `skills/CLAUDE.md` for detailed guide

## CI/CD & Automation

### GitHub Actions Workflows

**On Pull Requests:**
1. **Lint & Format** (`lint-format.yml`): Ruff checks on changed files
2. **Notebook Review** (`claude-notebook-review.yml`): AI review of notebooks
3. **Link Review** (`claude-link-review.yml`): AI validation of links
4. **Model Check** (`claude-model-check.yml`): AI validation of model usage
5. **Links Check** (`links.yml`): Lychee link checker
6. **Notebook Quality** (`notebook-quality.yml`): Structure validation

**Workflow Triggers:**
- Pull requests modify relevant files
- Manual dispatch for maintainers
- Push to main branch (for some workflows)

**Access Control:**
- Full CI for internal contributors (same repo)
- Limited API testing for external forks (cost control)

### Slash Commands

Available in Claude Code (also used by CI):

**`/notebook-review`**: Comprehensive notebook quality review
- Checks code quality, structure, best practices
- Validates API usage and error handling
- Posts findings as PR comment
- Allowed tools: Bash (gh commands), Read, Glob, Grep, WebFetch

**`/model-check`**: Validate Claude model usage
- Fetches current model list from docs
- Flags deprecated models
- Suggests using -latest aliases
- Posts findings as PR comment

**`/link-review`**: Review links for quality and security
- Checks for broken/malformed links
- Validates HTTPS usage
- Ensures links to current documentation
- Posts findings as PR comment

**Usage:**
```bash
# In Claude Code or as PR comment trigger
/notebook-review skills/my-notebook.ipynb
/model-check
/link-review README.md
```

## Common Tasks for AI Assistants

### Creating a New Notebook

1. **Choose appropriate directory** based on content:
   - `capabilities/` - Core Claude features
   - `tool_use/` - Function calling examples
   - `multimodal/` - Vision/image examples
   - `third_party/` - External service integrations
   - `skills/` - Skills API examples
   - `patterns/` - Design patterns and agents

2. **Follow existing notebook structure**:
   ```bash
   # Look at similar notebooks for reference
   ls capabilities/classification/*.ipynb
   ```

3. **Create with proper setup**:
   - Title and overview
   - Prerequisites section
   - Clear import cells
   - Environment variable usage
   - Step-by-step examples
   - Error handling

4. **Test thoroughly**:
   ```bash
   # Start fresh kernel in Jupyter
   # Run all cells from top to bottom
   # Verify all outputs are correct
   # No errors in any cells
   ```

5. **Validate before committing**:
   ```bash
   make check
   uv run python scripts/validate_notebooks.py your-notebook.ipynb
   /notebook-review your-notebook.ipynb  # In Claude Code
   ```

### Updating Existing Notebooks

1. **Read the notebook** to understand context
2. **Check for model updates** needed
3. **Preserve existing outputs** unless they're wrong
4. **Maintain consistent style** with rest of notebook
5. **Test changes** by running full notebook
6. **Validate** with tools before committing

### Adding Third-Party Integrations

1. **Create subdirectory** in `third_party/`:
   ```bash
   mkdir -p third_party/ServiceName
   cd third_party/ServiceName
   ```

2. **Add README.md** with:
   - Service overview
   - Setup instructions
   - API key requirements
   - Links to service docs

3. **Create example notebook(s)**:
   - Basic integration example
   - Practical use case
   - Error handling

4. **Update dependencies** if needed:
   ```toml
   # In pyproject.toml
   dependencies = [
       "anthropic>=0.71.0",
       "new-service>=1.0.0",
   ]
   ```

5. **Update main README.md** to link to new example

### Fixing Lint/Format Issues

**Automated fix:**
```bash
make fix  # Runs ruff check --fix and ruff format
```

**Manual review:**
```bash
make check  # See all issues without modifying files
```

**For specific files:**
```bash
uv run ruff check path/to/file.py --fix
uv run ruff format path/to/file.ipynb
```

### Responding to Claude AI Reviews

When CI posts a review comment:

1. **Read the feedback carefully**
2. **Address all ❌ critical issues** before merging
3. **Consider ⚠️ suggestions** (not always mandatory)
4. **Make changes** and push to same branch
5. **CI will re-review** automatically

### Creating Sample Data

1. **Keep files small**: <100KB preferred
2. **Use realistic but minimal data**: 10-50 rows typical
3. **Common formats**:
   - CSV for tabular data
   - JSON for structured data
   - TXT for text examples
   - Images: PNG/JPG for vision examples

4. **Location**: Store in subdirectory of cookbook
   ```
   capabilities/classification/sample_data/emails.csv
   multimodal/images/example.png
   ```

5. **Reference in notebooks**:
   ```python
   import pandas as pd
   df = pd.read_csv('sample_data/data.csv')
   ```

## Important Conventions & Gotchas

### File & Directory Naming

- **Directories**: `lowercase_with_underscores`
- **Notebooks**: `descriptive_name_with_underscores.ipynb`
- **Python scripts**: `lowercase_with_underscores.py`
- **Keep names clear and descriptive**

### API Key Management

**NEVER commit API keys:**
- Use `.env` file (git-ignored)
- Use `os.environ.get("ANTHROPIC_API_KEY")`
- Document in `.env.example`
- CI checks for secrets

**Example:**
```python
# ✅ Correct
import os
from anthropic import Anthropic

client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))
```

### Links & References

**Internal links**: Use relative paths
```markdown
[Classification Guide](../classification/guide.ipynb)
```

**External links**: Always HTTPS when possible
```markdown
[Anthropic Docs](https://docs.claude.com)
```

**Model documentation**: Link to current docs
```markdown
[Models Overview](https://docs.claude.com/en/docs/about-claude/models/overview)
```

### Notebook Cell Best Practices

**Empty cells**: Not allowed - remove them
```bash
# Validation will fail if empty cells exist
```

**Error outputs**: Clean before committing
- Remove error outputs from development
- Only include intentional error demonstrations
- Document why errors are shown

**Cell execution order**: Must be sequential
- Cell numbers should be 1, 2, 3...
- Not 1, 5, 3, 7... (indicates random execution)

**Restart kernel before final commit**:
```
Kernel → Restart & Run All
```

### Beta Features

**Skills API** (as of January 2025):
- Requires beta headers
- Uses `client.beta.*` namespace
- Code execution tool required
- File downloads use special methods
- See `skills/CLAUDE.md` for details

**Staying current**:
- Check Anthropic docs for latest features
- Update notebooks when APIs stabilize
- Document beta status in notebooks

## Testing & Validation

### Local Testing

**Before committing:**
```bash
# Format and lint
make fix

# Validate notebooks
uv run python scripts/validate_notebooks.py **/*.ipynb

# Run pre-commit on all files
uv run pre-commit run --all-files

# For notebooks with API calls (requires API key)
# Start Jupyter and run Kernel → Restart & Run All
jupyter notebook
```

### CI Testing

**Automatic on PR:**
- Ruff linting and formatting
- Notebook structure validation
- Link checking (lychee)
- Claude AI reviews (notebook, links, models)

**Manual trigger:**
- Maintainers can manually trigger workflows
- Use workflow_dispatch for specific PR reviews

### Test Data

**Keep minimal:**
- Use small token counts in examples
- Test with Haiku model for cost efficiency
- Document any expensive operations

**API key in tests:**
- Use environment variables
- CI has limited API access for external contributors
- Notebooks should handle missing API keys gracefully

## Resources & Documentation

### Official Documentation

- **Anthropic Docs**: https://docs.claude.com
- **API Reference**: https://docs.claude.com/en/api
- **Models Overview**: https://docs.claude.com/en/docs/about-claude/models/overview
- **Skills Documentation**: https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview
- **Anthropic Support**: https://support.anthropic.com
- **Discord Community**: https://www.anthropic.com/discord

### Repository Resources

- **Main README**: `/README.md`
- **Contributing Guide**: `/CONTRIBUTING.md`
- **Skills Guide**: `/skills/CLAUDE.md`
- **Makefile**: Common commands reference
- **Pyproject.toml**: Python configuration and dependencies

### External Resources

- **Anthropic Courses**: https://github.com/anthropics/courses
- **Claude API Fundamentals**: https://github.com/anthropics/courses/tree/master/anthropic_api_fundamentals
- **Anthropic on AWS**: https://github.com/aws-samples/anthropic-on-aws

## Troubleshooting Common Issues

### Dependency Issues

```bash
# Clear and reinstall
rm -rf .venv uv.lock
uv sync --all-extras

# Or force update
uv sync --upgrade
```

### Jupyter Kernel Issues

```bash
# Install kernel
uv run python -m ipykernel install --user --name=anthropic-cookbook

# Select in Jupyter/VSCode
# Kernel → Change Kernel → anthropic-cookbook
```

### Pre-commit Hook Issues

```bash
# Update hooks
uv run pre-commit autoupdate

# Clear cache and reinstall
uv run pre-commit clean
uv run pre-commit install
```

### Git Push Failures (403)

For Claude branches:
- Branch MUST start with `claude/`
- Branch MUST end with session ID
- Format: `claude/feature-description-<session-id>`
- Retry with exponential backoff (2s, 4s, 8s, 16s) for network errors

### API Errors

**Rate limiting**:
- Use Haiku for testing (cheaper, faster)
- Add delays between requests
- Cache responses when developing

**Authentication**:
```bash
# Verify API key is set
echo $ANTHROPIC_API_KEY

# Or check .env file
cat .env
```

## Contributing Checklist

When working on this repository:

- [ ] Create feature branch with proper naming
- [ ] Setup environment and install dependencies
- [ ] Add/update notebooks following guidelines
- [ ] Use environment variables for API keys
- [ ] Use current Claude models
- [ ] Test notebooks end-to-end (Restart & Run All)
- [ ] Run `make fix` to format and lint
- [ ] Validate notebooks with script
- [ ] Use conventional commit messages
- [ ] Push changes to feature branch
- [ ] Create PR with clear description
- [ ] Address CI feedback and Claude reviews
- [ ] Respond to maintainer feedback

## Additional Notes

### Repository Maintenance

**Regular updates needed:**
- Model references when new versions release
- Dependency versions (especially `anthropic` SDK)
- Documentation links to match current docs
- Examples to use latest API features

**Deprecation handling:**
- Update examples when APIs change
- Add deprecation notices to old patterns
- Provide migration guides when possible

### Performance Considerations

**Notebook execution time:**
- Skills generation: 1-2 minutes typical
- Keep examples focused and quick
- Document long-running operations

**Cost management:**
- Use Haiku for examples when possible
- Minimize token usage in demonstrations
- Document approximate costs for expensive operations

### Security

**Never commit:**
- API keys or credentials
- User data or PII
- Internal system details
- Secrets of any kind

**Review before commit:**
```bash
# Check for potential secrets
git diff --staged
```

---

**Last Updated**: January 2025

**For Questions**:
- Open an issue: https://github.com/anthropics/anthropic-cookbook/issues
- Join Discord: https://www.anthropic.com/discord
- Email security issues: security@anthropic.com
