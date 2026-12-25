app_id_substitution = configuration_data({'APP_ID': app_id})

desktop_file_template = configure_file(
  input: 'io.github.vani_tty1.memerist.desktop.in',
  output: '@0@.desktop.in'.format(app_id),
  configuration: app_id_substitution,
)

desktop_file = i18n.merge_file(
  input: desktop_file_template,
  output: '@0@.desktop'.format(app_id),
  type: 'desktop',
  po_dir: '../po',
  install: true,
  install_dir: get_option('datadir') / 'applications',
)
appstream_file = i18n.merge_file(
  input: 'io.github.vani_tty1.memerist.metainfo.xml.in',
  output: 'io.github.vani_tty1.memerist.metainfo.xml',
  po_dir: '../po',
  install: true,
  install_dir: get_option('datadir') / 'metainfo',
)

appstreamcli = find_program('appstreamcli', required: false)
if appstreamcli.found()
  test(
    'Validate appstream file',
    appstreamcli,
    args: ['validate', '--no-net', '--explain', appstream_file],
  )
endif

desktop_utils = find_program('desktop-file-validate', required: false)
if desktop_utils.found()
  test('Validate desktop file', desktop_utils, args: [desktop_file])
endif

install_data(
  'io.github.vani_tty1.memerist.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas',
)

install_data('io.github.vani_tty1.memerist.xml',
  install_dir: join_paths(get_option('datadir'), 'mime', 'packages')
)

gnome.compile_schemas(
  build_by_default: true,
  depend_files: files('io.github.vani_tty1.memerist.gschema.xml'),
)

compile_schemas = find_program('glib-compile-schemas', required: false, disabler: true)
test(
  'Validate schema file',
  compile_schemas,
  args: ['--strict', '--dry-run', meson.current_source_dir()],
)
subdir('icons')
