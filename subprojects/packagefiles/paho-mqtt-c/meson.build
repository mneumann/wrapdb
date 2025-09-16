project(
  'paho-mqtt-c',
  'c',
  version: '1.3.15',
  meson_version: '>=1.3.0',
)

# anl, uuid
# options: use_select
#       with_libuuid
#       with_libressl

sources = files(
  'src/MQTTTime.c',
  'src/MQTTProtocolClient.c',
  'src/Clients.c',
  'src/utf-8.c',
  'src/MQTTPacket.c',
  'src/MQTTPacketOut.c',
  'src/Messages.c',
  'src/Tree.c',
  'src/Socket.c',
  'src/Log.c',
  'src/MQTTPersistence.c',
  'src/Thread.c',
  'src/MQTTProtocolOut.c',
  'src/MQTTPersistenceDefault.c',
  'src/SocketBuffer.c',
  'src/LinkedList.c',
  'src/MQTTProperties.c',
  'src/MQTTReasonCodes.c',
  'src/Base64.c',
  'src/SHA1.c',
  'src/WebSocket.c',
  'src/Proxy.c',
)

if get_option('high_performance')
  sources += files(
    'src/StackTrace.c',
    'src/Heap.c',
  )
endif

cc = meson.get_compiler('c')

dl_dep = cc.find_library(
  'dl',
  required: false,
)
pthread_dep = dependency(
  'threads',
  required: false,
)
rt_dep = cc.find_library(
  'rt',
  required: false,
)

paho_mqtt_c_lib = library(
  'paho_mqtt_c',
  sources,
  dependencies: [dl_dep, pthread_dep, rt_dep],
  include_directories: include_directories('src'),
  c_shared_args: '-DPAHO_MQTT_IMPORTS=1',
  c_static_args: '-DPAHO_MQTT_STATIC=1',
)

paho_mqtt_c_dep = declare_dependency(
  include_directories: include_directories('src'),
  link_with: paho_mqtt_c_lib,
)
