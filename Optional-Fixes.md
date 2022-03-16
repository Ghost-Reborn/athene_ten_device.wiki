### Removing Arrow OS Prebuilts
```bash
sed -i '$ d' ~/arrow/build/make/envsetup.sh
rm -rf packages/apps/ArrowPrebuilts
```