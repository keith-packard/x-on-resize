#
# Copyright © 2011 Keith Packard <keithp@keithp.com>
#
# This program is free software; you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation; version 2 of the License.
#
# This program is distributed in the hope that it will be useful, but
# WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
# General Public License for more details.
#
# You should have received a copy of the GNU General Public License along
# with this program; if not, write to the Free Software Foundation, Inc.,
# 59 Temple Place, Suite 330, Boston, MA 02111-1307 USA.
#

project('x-on-resize', 'c',
	default_options: [
	  'buildtype=release',
	  'warning_level=2',
	],
	license : 'GPL-2',
	version: '0.3'
       )

libxrandr = dependency('xrandr', required: true)
libx11 = dependency('x11', required: true)

conf_data = configuration_data()
conf_data.set('PACKAGE_STRING', '"@0@"'.format(meson.project_version()))
configure_file(output: 'config.h',
	       configuration: conf_data)

configuration_inc = include_directories('.')

x_on_resize = executable('x-on-resize',
			 ['x-on-resize.c'],
			 dependencies: [libxrandr, libx11],
			 include_directories : configuration_inc,
			 install: true
			)

install_man('x-on-resize.1')
