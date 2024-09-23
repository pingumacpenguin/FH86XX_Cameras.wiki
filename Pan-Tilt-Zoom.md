Camera appears to expose some kind of PTZ soap/onvif interface.. 

https://www.onvif.org/onvif/specs/srv/ptz/ONVIF-PTZ-Service-Spec.pdf

For an example of the kind of thing I'm talking about, see->

https://pypi.org/project/pyptz/

... and ...

https://github.com/FalkTannhaeuser/python-onvif-zeep


More to come as I figure this out. 

Meanwhile, cast your eyes across this and see if you can make sense of it.

Strings from apollo relating to ptz
```
[1;36m[%s, line:%d] WARNING: ptz initing...
ap_cmd_ptz_getfacpos
ptz_dbg
ptz debug: ptz_dbg <1|0>
ptz_goto_preset
ptz goto preset: ptz_goto_preset <idx>
ptz_set_preset
ptz set preset: ptz_set_preset <idx>
ptz print debug infomation: ptz_debug
ptz_initmove
ptz init move: ptz_initmove [type]
ptz_getfacpos
get ptz position: ptz_getfacpos
ptz_getpos
get ptz position: ptz_getpos
ptz_gohome
ptz go home: ptz_gohome
ptz_speed
set ptz speed: ptz_speed [mode] [speed]
ptz_stop
stop ptz all: ptz_stop
ptz_move
ptz move: ptz_move [mode] [distance] <block>
profile_ptzcfgtoken
metadata_ptzstatus
metadata_ptzstatusposition
/mnt/sd/factory_test/no_ptz_init
ERROR: not get ptz pan min max pos
ERROR: not get ptz tilt min max pos
apl_ptz_inited
apl_ptz_absolute_move
apl_ptz_stop_all
apl_ptz_set_home_position
apl_ptz_set_preset
apl_ptz_set_preset_with_name
apl_ptz_get_preset_name_with_index
apl_ptz_remove_preset
apl_ptz_goto_preset
apl_ptz_goto_preset_with_index
apl_ptz_move
apl_ptz_move_single
[1;33mptz [%d] init move finished!
_apl_ptz_timer_proc
[%s, line:%d] INFO: g_apl_ptz_init=%d g_apl_ptz_init_move=%d
apl_set_ptz_last_info: flag %d, [%d,%d]
[1;31m[%s, line:%d] ERROR: Get ptz info fail
[1;31m[%s, line:%d] ERROR: service_ptz_set_preset fail: preset index=%d
[1;31m[%s, line:%d] ERROR: Get idle ptz preset fail
[1;31m[%s, line:%d] ERROR: Set ptz preset fail: %s
[%s, line:%d] INFO: Set ptz preset OK: %s
[1;31m[%s, line:%d] ERROR: Save ptz info fail
[%s, line:%d] INFO: Set ptz home OK
[%s, line:%d] INFO: Set ptz init OK
ptzopt_flag
ptzopt_ptztimeoutmin
ptzopt_ptztimeoutmax
onvif://www.onvif.org/type/ptz
apl_cloud_cmd_on_ptz_preset_go
apl_cloud_cmd_on_ptz_move
apl_cloud_cmd_on_ptz_goto_home
[0;32m[%s, line:%d]apl_cloud_cmd_on_ptz_preset_go stop all
[0;32m[%s, line:%d]apl_cloud_cmd_on_ptz_move stop all
[0;32m[%s, line:%d]apl_cloud_cmd_on_ptz_goto_home stop all
ptz_cruise_seconds
ipc_ptz
ptz_forbid_autosave
ptz_restrict
ptz_initmove_speed
ptz_preset_num
ptz_step_percent_p
ptz_step_percent_t
ptz_save_delay
ptz_trace_reset_time
ptz_trace_timeout
ptz_trace_reset_cnt
ptz_trace_forbid_time
ptz_cloud_speed_percent
ptz_trace_userstop_gohome
ptz_cfg_token
ptz_cfg_flag
ptz_cfg_name
ptz_cfg_nodetoken
ptz_cfg_defaultptzspeedpantiltx
ptz_cfg_defaultptzspeedpantilty
ptz_cfg_defaultptzspeedzoomx
ptz_cfg_defaultptztimeout
ptz_cfg_pantiltlimitsxmin
ptz_cfg_pantiltlimitsxmax
ptz_cfg_pantiltlimitsymin
ptz_cfg_pantiltlimitsymax
ptz_cfg_zoomlimitsxmin
ptz_cfg_zoomlimitsxmax
ptz_cfg_extensioneflip
ptz_cfg_extensionreverse
ptz_node_token
ptz_node_flag
ptz_node_name
ptz_node_absolutepantiltpositionspacexmin
ptz_node_absolutepantiltpositionspacexmax
ptz_node_absolutepantiltpositionspaceymin
ptz_node_absolutepantiltpositionspaceymax
ptz_node_absolutezoompositionspacexmin
ptz_node_absolutezoompositionspacexmax
ptz_node_relativepantilttranslationspacexmin
ptz_node_relativepantilttranslationspacexmax
ptz_node_relativepantilttranslationspaceymin
ptz_node_relativepantilttranslationspaceymax
ptz_node_relativezoomtranslationspacexmin
ptz_node_relativezoomtranslationspacexmax
ptz_node_continuouspantiltvelocityspacexmin
ptz_node_continuouspantiltvelocityspacexmax
ptz_node_continuouspantiltvelocityspaceymin
ptz_node_continuouspantiltvelocityspaceymax
ptz_node_continuouszoomvelocityspacexmin
ptz_node_continuouszoomvelocityspacexmax
ptz_node_pantiltspeedspacexmin
ptz_node_pantiltspeedspacexmax
ptz_node_zoomspeedspacexmin
ptz_node_zoomspeedspacexmax
ptz_node_maximumnumberofpresets
ptz_node_homesupported
ptz_node_maximumnumberofpresettours
ptz_node_fixedhomeposition
ptz_home_dev_preset
ptz_home_pan_pos
ptz_home_tilt_pos
ptz_home_zoom_pos
ptz_home_focus_pos
ptz_last_pan_pos
ptz_last_tilt_pos
ptz_last_zoom_pos
ptz_last_focus_pos
ptz_last_iris_pos
ptz_last_pan_speed
ptz_last_tilt_speed
ptz_last_zoom_speed
ptz_last_focus_speed
ptz_last_iris_speed
ptz_preset_flag
ptz_preset_token
ptz_preset_name
ptz_preset_profile_token
ptz_preset_pantiltx
ptz_preset_pantilty
ptz_preset_zoomx
ptz_preset_focusx
ptz_preset_dev_preset
/var/ap/ptz_pos
yservice_proc_on_ptz_move
yservice_proc_on_ptz_stop
ptz_pan
ptz_tilt
ptz_zoom
ptz_focus
ut_ptz_mode_waiting_done
ut_ptz_waiting_done
_ut_ptz_init_move
_ut_ptz_init_move_proc
ptz_home_pos_pan
ptz_home_pos_tilt
service_ptz_deinit
service_ptz_stop_all
_service_ptz_check_type
[1;31m[%s, line:%d] ERROR: not support gpio ptz type
[1;31m[%s, line:%d] ERROR: unknown ptz type: %d
ptz_type
ptz_coop
ai_mute_when_ptz
ircut_disable_when_ptz
qn_iotype_user_ipcam_set_ptz_req
qn_iotype_user_ipcam_set_ptz_pos_req
qn_iotype_user_ipcam_goto_ptz_origin_req
qn_iotype_user_ipcam_adjust_ptz_req
ptzPos type [%d] pos[%d %d]
[1;31m[%s, line:%d] ptz cmd[%d] not support!
<tptz:AbsoluteMoveResponse />
<tptz:ContinuousMoveResponse />
<tptz:GetCompatibleConfigurationsResponse>
</tptz:GetCompatibleConfigurationsResponse>
<tptz:GetConfigurationOptionsResponse>
<tptz:PTZConfigurationOptions>
</tptz:PTZConfigurationOptions>
</tptz:GetConfigurationOptionsResponse>
<tptz:GetConfigurationResponse>
<tptz:PTZConfiguration token="%s" MoveRamp="%d" PresetRamp="%d" PresetTourRamp="%d">
</tptz:GetConfigurationResponse>
<tptz:GetConfigurationsResponse>
<tptz:PTZConfiguration token="%s">
</tptz:PTZConfiguration>
</tptz:GetConfigurationsResponse>
<tptz:GetNodeResponse>
</tptz:GetNodeResponse>
<tptz:GetNodesResponse>
</tptz:GetNodesResponse>
<tptz:GetPresetsResponse>
<tptz:Preset token="%s">
</tptz:Preset>
</tptz:GetPresetsResponse>
<tptz:GetServiceCapabilitiesResponse>
</tptz:GetServiceCapabilitiesResponse>
<tds:Service><tds:Namespace>http://www.onvif.org/ver20/ptz/wsdl</tds:Namespace><tds:XAddr>%s</tds:XAddr>
<tptz:GotoHomePositionResponse />
<tptz:GotoPresetResponse />
<tt:DefaultAbsolutePantTiltPositionSpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/PositionGenericSpace</tt:DefaultAbsolutePantTiltPositionSpace>
<tt:DefaultAbsoluteZoomPositionSpace>http://www.onvif.org/ver10/tptz/ZoomSpaces/PositionGenericSpace</tt:DefaultAbsoluteZoomPositionSpace>
<tt:DefaultRelativePanTiltTranslationSpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/TranslationGenericSpace</tt:DefaultRelativePanTiltTranslationSpace>
<tt:DefaultRelativeZoomTranslationSpace>http://www.onvif.org/ver10/tptz/ZoomSpaces/TranslationGenericSpace</tt:DefaultRelativeZoomTranslationSpace>
<tt:DefaultContinuousPanTiltVelocitySpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/VelocityGenericSpace</tt:DefaultContinuousPanTiltVelocitySpace>
<tt:DefaultAbsolutePantTiltPositionSpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/PositionGenericSpace</tt:DefaultAbsolutePantTiltPositionSpace><tt:DefaultAbsoluteZoomPositionSpace>http://www.onvif.org/ver10/tptz/ZoomSpaces/PositionGenericSpace</tt:DefaultAbsoluteZoomPositionSpace><tt:DefaultRelativePanTiltTranslationSpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/TranslationGenericSpace</tt:DefaultRelativePanTiltTranslationSpace><tt:DefaultRelativeZoomTranslationSpace>http://www.onvif.org/ver10/tptz/ZoomSpaces/TranslationGenericSpace</tt:DefaultRelativeZoomTranslationSpace><tt:DefaultContinuousPanTiltVelocitySpace>http://www.onvif.org/ver10/tptz/PanTiltSpaces/VelocityGenericSpace</tt:DefaultContinuousPanTiltVelocitySpace><tt:DefaultContinuousZoomVelocitySpace>http://www.onvif.org/ver10/tptz/ZoomSpaces/VelocityGenericSpace</tt:DefaultContinuousZoomVelocitySpace>
<tt:PanTilt x="%0.1f" y="%0.1f" space="http://www.onvif.org/ver10/tptz/PanTiltSpaces/GenericSpeedSpace" />
<tt:Zoom x="%0.1f" space="http://www.onvif.org/ver10/tptz/ZoomSpaces/ZoomGenericSpeedSpace" />
<tt:PanTiltLimits><tt:Range><tt:URI>http://www.onvif.org/ver10/tptz/PanTiltSpaces/PositionGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange><tt:YRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:YRange></tt:Range></tt:PanTiltLimits>
<tt:ZoomLimits><tt:Range><tt:URI>http://www.onvif.org/ver10/tptz/ZoomSpaces/PositionGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:Range></tt:ZoomLimits>
<tptz:PTZNode token="%s" FixedHomePosition="%s">
</tptz:PTZNode>
<tptz:Capabilities EFlip="%s" Reverse="%s" GetCompatibleConfigurations="%s" MoveStatus="%s" StatusPosition="%s" />
<tptz:RelativeMoveResponse />
<tptz:RemovePresetResponse />
<tptz:SetConfigurationResponse />
<tptz:SetHomePositionResponse />
<tptz:SetPresetResponse><tptz:PresetToken>%s</tptz:PresetToken></tptz:SetPresetResponse>
<tptz:GetStatusResponse>
<tptz:PTZStatus>
<tt:PanTilt x="%0.1f" y="%0.1f" space="http://www.onvif.org/ver10/tptz/PanTiltSpaces/PositionGenericSpace" />
<tt:Zoom x="%0.1f" space="http://www.onvif.org/ver10/tptz/ZoomSpaces/PositionGenericSpace" />
</tptz:PTZStatus>
</tptz:GetStatusResponse>
<tptz:StopResponse />
<tt:AbsolutePanTiltPositionSpace><tt:URI>http://www.onvif.org/ver10/tptz/PanTiltSpaces/PositionGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange><tt:YRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:YRange></tt:AbsolutePanTiltPositionSpace>
<tt:AbsoluteZoomPositionSpace><tt:URI>http://www.onvif.org/ver10/tptz/ZoomSpaces/PositionGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:AbsoluteZoomPositionSpace>
<tt:RelativePanTiltTranslationSpace><tt:URI>http://www.onvif.org/ver10/tptz/PanTiltSpaces/TranslationGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange><tt:YRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:YRange></tt:RelativePanTiltTranslationSpace>
<tt:RelativeZoomTranslationSpace><tt:URI>http://www.onvif.org/ver10/tptz/ZoomSpaces/TranslationGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:RelativeZoomTranslationSpace>
<tt:ContinuousPanTiltVelocitySpace><tt:URI>http://www.onvif.org/ver10/tptz/PanTiltSpaces/VelocityGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange><tt:YRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:YRange></tt:ContinuousPanTiltVelocitySpace>
<tt:ContinuousZoomVelocitySpace><tt:URI>http://www.onvif.org/ver10/tptz/ZoomSpaces/VelocityGenericSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:ContinuousZoomVelocitySpace>
<tt:PanTiltSpeedSpace><tt:URI>http://www.onvif.org/ver10/tptz/PanTiltSpaces/GenericSpeedSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:PanTiltSpeedSpace>
<tt:ZoomSpeedSpace><tt:URI>http://www.onvif.org/ver10/tptz/ZoomSpaces/ZoomGenericSpeedSpace</tt:URI><tt:XRange><tt:Min>%0.1f</tt:Min><tt:Max>%0.1f</tt:Max></tt:XRange></tt:ZoomSpeedSpace>
tptz:PTZConfigurationToken
tptz:NodeToken
http://www.onvif.org/ver20/ptz/wsdl/GetNodesResponse
ptz_service
[motrk] angle_his : %lf ptz moved : %lf
[motrk]  mov_x : %lf ptz speed : %lf  object speed :%lf move too fast, maybe lost target
[motrk] mov_x : %lf ptz speed : %lf  object speed :%lf angle_max : %lf angle2 : %lf angle : %lf
[motrk] [push 1] ptz is moving
[motrk] [push 2] ptz is moving
ut_create_ptz_pwm_obj
ut_ptz_pwm_init
ut_ptz_pwm_deinit
ut_ptz_pwm_set_speed
ut_ptz_pwm_init_move
ut_ptz_pwm_absolute_move
ut_ptz_pwm_relative_move
ut_ptz_pwm_continuous_move
ut_ptz_pwm_stop
ut_ptz_pwm_set_preset
ut_ptz_pwm_set_preset_position
ut_ptz_pwm_get_preset_position
ut_ptz_pwm_delete_preset
ut_ptz_pwm_goto_preset
ut_ptz_pwm_goto_position
ut_ptz_pwm_msg_on_init
ut_ptz_pwm_msg_on_absolute_move
ut_ptz_pwm_msg_on_relative_move
ut_ptz_pwm_stop_proc
ut_ptz_pwm_msg_on_continuos_move
[1;31m[%s, line:%d] ERROR: malloc ptz pwm context fail
[1;31m[%s, line:%d] ERROR: invalid ptz pwm context
[1;31m[%s, line:%d] ERROR: %s: ut_ptz_pwm_get_move_time fail
ut_pwm_start_ptz
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope" xmlns:e="http://www.w3.org/2003/05/soap-encoding" xmlns:wsa="http://www.w3.org/2005/08/addressing" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:wsaw="http://www.w3.org/2006/05/addressing/wsdl" xmlns:wsnt="http://docs.oasis-open.org/wsn/b-2" xmlns:wstop="http://docs.oasis-open.org/wsn/t-1" xmlns:wsntw="http://docs.oasis-open.org/wsn/bw-2" xmlns:wsrf-rw="http://docs.oasis-open.org/wsrf/rw-2" xmlns:wsrf-r="http://docs.oasis-open.org/wsrf/r-2" xmlns:wsrf-bf="http://docs.oasis-open.org/wsrf/bf-2" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl" xmlns:wsoap12="http://schemas.xmlsoap.org/wsdl/soap12" xmlns:http="http://schemas.xmlsoap.org/wsdl/http" xmlns:d="http://schemas.xmlsoap.org/ws/2005/04/discovery" xmlns:wsadis="http://schemas.xmlsoap.org/ws/2004/08/addressing" xmlns:tt="http://www.onvif.org/ver10/schema" xmlns:tns1="http://www.onvif.org/ver10/topics" xmlns:tds="http://www.onvif.org/ver10/device/wsdl" xmlns:trt="http://www.onvif.org/ver10/media/wsdl" xmlns:tev="http://www.onvif.org/ver10/events/wsdl" xmlns:timg="http://www.onvif.org/ver20/imaging/wsdl" xmlns:tst="http://www.onvif.org/ver10/storage/wsdl" xmlns:dn="http://www.onvif.org/ver10/network/wsdl" xmlns:tptz="http://www.onvif.org/ver20/ptz/wsdl" xmlns:tan="http://www.onvif.org/ver20/analytics/wsdl" xmlns:axt="http://www.onvif.org/ver20/analytics" xmlns:tmd="http://www.onvif.org/ver10/deviceIO/wsdl" xmlns:ter="http://www.onvif.org/ver10/error">

```

Soap related strings.

```
strings app/abin/apollo |grep soap
                             soap_rx:   onvif soap rx log
                             soap_tx:   onvif soap_tx log
dbg_soap_rx
dbg_soap_tx
<s:Header><wsa:MessageID>uuid:%s</wsa:MessageID><wsa:To>urn:schemas-xmlsoap-org:ws:2005:04:discovery</wsa:To><wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/Bye</wsa:Action></s:Header>
<?xml version="1.0" encoding="UTF-8"?><s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope" xmlns:enc="http://www.w3.org/2003/05/soap-encoding" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing" xmlns:wsa5="http://www.w3.org/2005/08/addressing" xmlns:d="http://schemas.xmlsoap.org/ws/2005/04/discovery" xmlns:dn="http://www.onvif.org/ver10/network/wsdl" xmlns:tt="http://www.onvif.org/ver10/schema" xmlns:tds="http://www.onvif.org/ver10/device/wsdl">
<s:Header><wsa:MessageID>uuid:%s</wsa:MessageID><wsa:To>urn:schemas-xmlsoap-org:ws:2005:04:discovery</wsa:To><wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/Hello</wsa:Action></s:Header>
<s:Header><wsa:MessageID>uuid:%s</wsa:MessageID><wsa:RelatesTo>%s</wsa:RelatesTo><wsa:To>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</wsa:To><wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/ProbeMatches</wsa:Action></s:Header>
Content-Type: application/soap+xml; charset=utf-8; action="%s"
soap_http_rly
soap_http_err_rly
soap_FirmwareUpgradeThread
soap_FirmwareUpgrade
soap_GetAudioDecoderConfigurationOptions
../onvif/soap.c
soap_GetCompatibleAudioDecoderConfigurations
Server: hsoap/2.8
http://www.w3.org/2005/08/addressing/soap/fault
[1;35msoap_err_rly: name="%s" reason="%s"
Server: hsoap/2.8
Server: hsoap/2.8
[1;32msoap node name[%s]. (%d.%d.%d.%d)
soap_process::rx xml:
application/soap+xml
../onvif/soap_parser.c
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope" xmlns:e="http://www.w3.org/2003/05/soap-encoding" xmlns:wsa="http://www.w3.org/2005/08/addressing" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:wsaw="http://www.w3.org/2006/05/addressing/wsdl" xmlns:wsnt="http://docs.oasis-open.org/wsn/b-2" xmlns:wstop="http://docs.oasis-open.org/wsn/t-1" xmlns:wsntw="http://docs.oasis-open.org/wsn/bw-2" xmlns:wsrf-rw="http://docs.oasis-open.org/wsrf/rw-2" xmlns:wsrf-r="http://docs.oasis-open.org/wsrf/r-2" xmlns:wsrf-bf="http://docs.oasis-open.org/wsrf/bf-2" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl" xmlns:wsoap12="http://schemas.xmlsoap.org/wsdl/soap12" xmlns:http="http://schemas.xmlsoap.org/wsdl/http" xmlns:d="http://schemas.xmlsoap.org/ws/2005/04/discovery" xmlns:wsadis="http://schemas.xmlsoap.org/ws/2004/08/addressing" xmlns:tt="http://www.onvif.org/ver10/schema" xmlns:tns1="http://www.onvif.org/ver10/topics" xmlns:tds="http://www.onvif.org/ver10/device/wsdl" xmlns:trt="http://www.onvif.org/ver10/media/wsdl" xmlns:tev="http://www.onvif.org/ver10/events/wsdl" xmlns:timg="http://www.onvif.org/ver20/imaging/wsdl" xmlns:tst="http://www.onvif.org/ver10/storage/wsdl" xmlns:dn="http://www.onvif.org/ver10/network/wsdl" xmlns:tptz="http://www.onvif.org/ver20/ptz/wsdl" xmlns:tan="http://www.onvif.org/ver20/analytics/wsdl" xmlns:axt="http://www.onvif.org/ver20/analytics" xmlns:tmd="http://www.onvif.org/ver10/deviceIO/wsdl" xmlns:ter="http://www.onvif.org/ver10/error">

```

More exploring necessary.