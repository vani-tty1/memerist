
scalable_dir = 'hicolor' / 'scalable' / 'apps'
install_data(
  scalable_dir / '@0@.svg'.format(app_id),
  install_dir: get_option('datadir') / 'icons' / scalable_dir,
)

symbolic_dir = 'hicolor' / 'symbolic' / 'apps'
install_data(
  symbolic_dir / 'io.github.vani_tty1.memerist-symbolic.svg',
  rename: '@0@-symbolic.svg'.format(app_id),
  install_dir: get_option('datadir') / 'icons' / symbolic_dir,
)
