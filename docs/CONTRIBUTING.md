# Katkı Kuralları

## 🌿 Branch Stratejisi
- `main`: Production branch (direkt push yasak)
- `develop`: Development branch
- `feature/quiz-animations`: Feature branches
- `fix/android-crash`: Bug fix branches

## 📝 Commit Mesaj Formatı
```
<type>(<scope>): <kısa açıklama>

Örnekler:
feat(quiz): swipe gesture eklendi
fix(auth): login crash düzeltildi
docs(readme): kurulum adımları güncellendi
refactor(store): zustand store refactor edildi
```

**Type'lar**: feat, fix, docs, style, refactor, test, chore

## 🔄 Pull Request Süreci
1. Feature branch oluştur: `git checkout -b feature/quiz-swipe`
2. Değişiklikleri yap ve commit et
3. Push: `git push origin feature/quiz-swipe`
4. GitHub'da PR aç (develop ← feature/quiz-swipe)
5. CI kontrollerinin geçmesini bekle ✅
6. Code review al
7. Merge (Squash and merge tercih et)

## ✅ PR Checklist
- [ ] TypeScript hataları yok
- [ ] ESLint warnings temizlendi
- [ ] Prettier ile formatlandı (otomatik)
- [ ] Değişiklik test edildi
- [ ] Screenshots eklendi (UI değişikliği varsa)

## 🚫 Yapılmaması Gerekenler
- ❌ Direkt main'e push
- ❌ Commit message standartlarını ihlal
- ❌ console.log bırakmak (warning verir)
- ❌ TypeScript any kullanmak (error verir)