# Contributing to Deep Learning Perceptrons

Thank you for your interest in contributing to this project! We welcome contributions from the community. This document provides guidelines and instructions for contributing.

## Code of Conduct

- Be respectful and inclusive
- Welcome diverse perspectives
- Provide constructive feedback
- Help create a positive learning environment

## How to Contribute

### Reporting Bugs

If you find a bug, please create an issue with:

1. **Clear description** - What is the bug?
2. **Steps to reproduce** - How can we reproduce it?
3. **Expected behavior** - What should happen?
4. **Actual behavior** - What actually happens?
5. **Environment** - Python version, OS, relevant packages
6. **Screenshots/outputs** - If applicable

### Suggesting Enhancements

Enhancement suggestions are welcome! Please include:

1. **Clear description** - What enhancement would be useful?
2. **Use case** - Why would this be beneficial?
3. **Example implementation** - If you have ideas on how to implement it
4. **Alternatives considered** - Other approaches you thought of

### Contributing Code

#### Setup Development Environment

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/deep-learning-perceptrons.git
cd deep-learning-perceptrons

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Optional: Install development tools
pip install black flake8 pytest
```

#### Making Changes

1. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Keep changes focused on one feature/fix
   - Follow PEP 8 style guidelines
   - Add comments for complex logic
   - Update notebooks with clear markdown explanations

3. **Test your changes**
   - Run the notebooks to ensure they work
   - Verify outputs are correct
   - Check for errors and warnings

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of changes"
   ```

#### Code Style Guidelines

- Follow PEP 8 Python style guide
- Use meaningful variable names
- Keep functions focused and modular
- Add docstrings to functions
- Comment complex algorithms

Example:
```python
def calculate_perceptron_output(X, weights):
    """
    Calculate perceptron output.
    
    Parameters:
    -----------
    X : array-like, shape (n_features,)
        Input features
    weights : array-like, shape (n_features,)
        Model weights
        
    Returns:
    --------
    output : int
        Binary classification output (0 or 1)
    """
    z = np.dot(X, weights)
    return 1 if z > 0 else 0
```

#### Notebook Guidelines

When contributing notebooks:

1. **Markdown Cells**
   - Start with a clear title
   - Explain concepts before code
   - Include learning objectives
   - Provide intuitive explanations

2. **Code Cells**
   - Keep cells focused on one task
   - Add comments for non-obvious logic
   - Use descriptive variable names
   - Include visualization where helpful

3. **Outputs**
   - Clear and informative
   - Include visualizations
   - Show key results

### Submitting Changes

1. **Push your branch**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create a Pull Request (PR)**
   - Go to the GitHub repository
   - Click "New Pull Request"
   - Select your branch
   - Provide a clear description:
     - What does this PR do?
     - Why is it needed?
     - What problems does it solve?

3. **PR Description Template**
   ```
   ## Description
   Brief description of the changes
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Tutorial/notebook addition
   
   ## Related Issues
   Closes #(issue number)
   
   ## How to Test
   Steps to verify the changes work
   
   ## Checklist
   - [ ] Code follows style guidelines
   - [ ] Notebooks run without errors
   - [ ] Documentation is updated
   - [ ] Changes are well-commented
   ```

### Review Process

- Maintainers will review your PR
- Feedback and suggestions may be provided
- Continue discussion in comments
- Update your PR based on feedback
- Once approved, your PR will be merged!

## Types of Contributions

### 1. Documentation Improvements
- Fix typos or clarify explanations
- Improve README or guides
- Add more examples
- Create tutorials

**How to contribute:**
- Edit markdown files or notebooks
- Ensure clarity and accuracy
- Test all code examples

### 2. New Tutorials
- Create notebooks demonstrating new concepts
- Focus on perceptron fundamentals
- Include real-world examples
- Add visualizations

**Requirements:**
- Clear learning objectives
- Well-commented code
- Reproducible outputs
- Appropriate dataset (or generate one)

### 3. Bug Fixes
- Fix errors in existing code
- Correct dataset issues
- Resolve visualization problems

**How to contribute:**
- Clear bug report in PR
- Minimal reproduction example
- Before/after comparison

### 4. Code Improvements
- Performance optimizations
- Cleaner implementations
- Better visualizations
- Enhanced visualizations

**Guidelines:**
- Maintain readability
- Keep educational value
- Document changes clearly

### 5. Additional Resources
- Add helpful links in README
- Recommend papers/articles
- Link to related projects
- Create comparison notebooks

## Development Workflow Summary

```
1. Fork the repository
   ↓
2. Clone your fork
   ↓
3. Create a feature branch
   ↓
4. Make changes & test
   ↓
5. Commit with clear messages
   ↓
6. Push to your fork
   ↓
7. Create a Pull Request
   ↓
8. Address feedback
   ↓
9. Merge & celebrate! 🎉
```

## Important Notes

### Before Starting

- Check existing issues to avoid duplicates
- Discuss major changes before implementing
- Read existing code to understand patterns

### During Development

- Keep commits focused and logical
- Write clear commit messages
- Test thoroughly
- Keep PRs focused (one feature per PR)

### Before Submitting

- Verify all notebooks run without errors
- Check formatting and style
- Update documentation if needed
- Review your own changes first

## Questions?

- Check existing issues and PRs
- Open a new discussion/issue
- Feel free to reach out!

## Recognition

Contributors will be:
- Credited in README
- Listed in commit history
- Acknowledged in releases

---

Thank you for contributing to Deep Learning Perceptrons! Your help makes this project better for everyone. 🙌
