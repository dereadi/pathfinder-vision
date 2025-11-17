# Contributing to Pathfinder Vision

Thank you for your interest in contributing to Pathfinder Vision! This document provides guidelines and instructions for contributing.

## How to Contribute

### Reporting Issues

If you find a bug or have a feature request:

1. Check if the issue already exists in [GitHub Issues](https://github.com/cherokee-ai/pathfinder-vision/issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Your environment (OS, Prometheus version, etc.)

### Contributing Code

1. **Fork the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/pathfinder-vision.git
   cd pathfinder-vision
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow existing code style
   - Test on actual infrastructure
   - Update documentation if needed

4. **Commit with clear messages**
   ```bash
   git commit -m "Add GPU temperature alerting dashboard"
   ```

5. **Push and create Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```

   Then open a PR on GitHub with:
   - Description of changes
   - Screenshots (for dashboards)
   - Testing done

### Contributing Dashboards

New dashboards are especially welcome! When contributing a dashboard:

1. **Test thoroughly** on your infrastructure
2. **Export JSON** from Grafana (Share → Export)
3. **Place in `dashboards/` directory** with descriptive name
4. **Document in README** - add description of what it monitors
5. **Include screenshot** in PR

**Dashboard guidelines:**
- Use template variables for flexibility
- Include helpful descriptions in panels
- Set reasonable refresh rates (5s-1m)
- Use appropriate visualizations
- Test with different time ranges

### Contributing Exporters

If you've created a custom exporter for AI/ML infrastructure:

1. **Document clearly** - what metrics it collects
2. **Include installation instructions**
3. **Provide example Prometheus scrape config**
4. **Add dashboard** that uses the metrics

### Documentation Improvements

Documentation is code! Improvements to:
- README clarity
- Installation instructions
- Troubleshooting guides
- Architecture docs

are always welcome.

## Development Guidelines

### Testing

Before submitting:
- Test installation on clean system
- Verify dashboards display correctly
- Check Prometheus is scraping metrics
- Test with different time ranges

### Code Style

**Scripts:**
- Use bash for deployment scripts
- Include error handling
- Comment complex sections

**Configuration:**
- YAML for configs
- Include comments explaining options
- Provide examples

**Dashboards:**
- Clear panel titles
- Helpful descriptions
- Consistent color schemes
- Appropriate units

### Commit Messages

Use clear, descriptive commit messages:

```
Good:
- Add PostgreSQL replication lag dashboard
- Fix GPU exporter port configuration
- Update quickstart with Ubuntu 22.04 instructions

Bad:
- fix bug
- update
- changes
```

## Community Guidelines

### Be Respectful

- Welcome newcomers
- Assume good intentions
- Provide constructive feedback
- Help others learn

### Stay Focused

- Keep discussions on-topic
- Respect maintainers' time
- Search before asking questions
- Provide context in issues

## Getting Help

- **Questions**: Use [GitHub Discussions](https://github.com/cherokee-ai/pathfinder-vision/discussions)
- **Bugs**: Open an issue
- **Feature requests**: Open an issue with "Feature:" prefix

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 License.

---

**Thank you for contributing to Pathfinder Vision!**

For Seven Generations. 🔥
