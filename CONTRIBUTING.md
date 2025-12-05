# Contributing to Team LIKHA Projects

Thank you for your interest in contributing! This document provides guidelines for contributing to any repository under the Team LIKHA organization.

## 🌿 Branching Strategy

We use a simplified Git flow:

```
main          ← Production-ready code (protected)
  └── dev     ← Integration branch for features
       ├── feature/your-feature-name
       ├── fix/bug-description
       └── docs/documentation-updates
```

### Branch Naming Convention

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/short-description` | `feature/voice-input` |
| Bug Fix | `fix/issue-description` | `fix/prescription-ocr` |
| Documentation | `docs/what-changed` | `docs/api-endpoints` |
| Hotfix | `hotfix/critical-issue` | `hotfix/auth-bypass` |

## 💻 Development Workflow

### 1. Start Working on a Task

```bash
# Sync with latest dev
git checkout dev
git pull origin dev

# Create your branch
git checkout -b feature/your-feature-name
```

### 2. Make Your Changes

- Write clean, readable code
- Follow the project's coding style
- Add comments for complex logic
- Update documentation if needed

### 3. Commit Your Work

Use **conventional commits** for clear history:

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, no code change
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**
```bash
git commit -m "feat(voice): add Bikol language detection"
git commit -m "fix(prescription): improve OCR accuracy for handwritten text"
git commit -m "docs(api): add endpoint documentation for triage"
```

### 4. Push and Create a Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a PR on GitHub targeting the `dev` branch.

## 📝 Pull Request Guidelines

When creating a PR:

1. **Use the PR template** (auto-loaded)
2. **Link related issues** using `Closes #123` or `Fixes #123`
3. **Add screenshots/recordings** for UI changes
4. **Request review** from at least one team member
5. **Ensure CI passes** before requesting review

### PR Checklist

- [ ] Code follows project style guidelines
- [ ] Self-reviewed my own code
- [ ] Added comments for complex logic
- [ ] Updated documentation if needed
- [ ] Tested changes locally
- [ ] No console errors or warnings

## 🧪 Testing

Before submitting a PR:

1. Test your changes locally
2. Verify no breaking changes to existing features
3. For frontend changes, test on multiple screen sizes
4. For API changes, test all affected endpoints

## 📁 Project Structure (MyNaga Gabay)

```
mynaga-gabay/
├── mobile/          # Flutter app (Choi)
├── web/             # Next.js frontend (Meg, Jeremiah)
├── api/             # Backend API (Jeremiah)
├── ai/              # AI/RAG components (Jacob, Sheane)
├── docs/            # Documentation
└── scripts/         # Utility scripts
```

## 👥 Team Assignments

| Area | Primary Owner | Reviewer |
|------|---------------|----------|
| Mobile (Flutter) | Choi | Meg |
| Web (Next.js/React) | Meg | Jeremiah |
| Backend API | Jeremiah | Jacob |
| AI/Voice/RAG | Jacob, Sheane | Jeremiah |
| UI/UX Design | Meg | All |

## 🆘 Need Help?

- **Stuck?** Ask in the team group chat
- **Found a bug?** Create an issue using the bug template
- **Have an idea?** Create an issue using the feature request template

---

*Happy coding! Let's build something amazing for Naga City! 🇵🇭*
