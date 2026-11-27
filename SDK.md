## https://github.com/duk142857?tab=repositories
# SDK Parameter Table

## Structure Parameters
```text
PyTypeObject: +0x08 ob_type; +0x18 tp_name; +0x20 basicsize; +0xF0 tp_members; +0xF8 tp_getset; +0x108 tp_dict
dict: entries = ma_keys + 0x20 + (1 << dk_log2_size); entry stride 0x10; key@+0, value@+8; Unicode text@key+0x28
member_descriptor: d_member@+0x28; PyMemberDef name@+0, type@+8, offset@+0x10
PyMemberDef stride 0x28: name@0, type@8, offset@0x10, flags@0x18, doc@0x20
```


## Verified RVAs
```
PyType_Type 0x69DC060 | PyUnicode_Type 0x69E89E0 | PyDict_Type 0x69E4240 | member_descriptor 0x69E2140
```

## Field Table (83 Classes, 240 Fields with Offsets)

### DistAoiInfo  (basicsize=152)
```cpp
  +0x10    check_entity_owner_is_player  obj*   [tp_members]
  +0x18    daoi                          obj*   [tp_members]
  +0x20    eid                           obj*   [tp_members]
  +0x28    entity                        obj*   [tp_members]
  +0x30    entity_type                   obj*   [tp_members]
  +0x38    in_aoi_dist                   obj*   [tp_members]
  +0x40    in_aoi_ts                     obj*   [tp_members]
  +0x48    is_enemy_camp                 obj*   [tp_members]
  +0x50    is_force_aoi                  obj*   [tp_members]
  +0x58    last_entity_camp              obj*   [tp_members]
  +0x60    last_player_camp              obj*   [tp_members]
  +0x68    not_pick_other_drone          obj*   [tp_members]
  +0x70    out_aoi_ts                    obj*   [tp_members]
  +0x78    pick_by_simple                obj*   [tp_members]
  +0x80    pick_trans_mode               obj*   [tp_members]
  +0x88    quality_vis                   obj*   [tp_members]
```

### PlayRequest  (basicsize=112)
```cpp
  +0x10    duration                      obj*   [tp_members]
  +0x18    enqueue_seq                   obj*   [tp_members]
  +0x20    event_path                    obj*   [tp_members]
  +0x30    interrupt                     obj*   [slot]
  +0x38    pending_since                 obj*   [slot]
  +0x40    poll_interval                 obj*   [slot]
  +0x50    queue_id                      obj*   [slot]
  +0x58    source_entity_id              obj*   [slot]
  +0x60    voice_id                      obj*   [slot]
  +0x68    waiting_time                  obj*   [slot]
```

### CompetitionInfoClient  (basicsize=96)
```cpp
  +0x10    appoint_time                  obj*   [tp_members]
  +0x18    creator_id                    obj*   [tp_members]
  +0x20    invite_msg_id                 obj*   [tp_members]
  +0x28    invite_village_ids            obj*   [tp_members]
  +0x30    join_village_ids              obj*   [tp_members]
  +0x38    join_village_strongholds      obj*   [tp_members]
  +0x40    master_village_id             obj*   [tp_members]
  +0x48    team_id                       obj*   [tp_members]
  +0x50    village_info                  obj*   [tp_members]
  +0x58    village_num                   obj*   [tp_members]
```

### PipeSubUsage  (basicsize=80)
```cpp
  +0x10    clone_count                   obj*   [tp_members]
  +0x18    entries                       obj*   [tp_members]
  +0x20    onload_count                  obj*   [tp_members]
  +0x28    onload_incomplete             obj*   [tp_members]
  +0x30    onload_ms                     obj*   [tp_members]
  +0x38    session_ref                   obj*   [tp_members]
  +0x40    spans                         obj*   [tp_members]
  +0x48    ui_ref                        obj*   [tp_members]
```

### TaskSharedData  (basicsize=80)
```cpp
  +0x10    all_players_dict              obj*   [tp_members]
  +0x18    bt_entities                   obj*   [tp_members]
  +0x20    enemy_drone_monsters          obj*   [tp_members]
  +0x28    float_buildings               obj*   [tp_members]
  +0x30    float_monsters                obj*   [tp_members]
  +0x38    friend_drone_monsters         obj*   [tp_members]
  +0x40    other_monsters                obj*   [tp_members]
  +0x48    pet_monsters                  obj*   [tp_members]
```

### BatchTask  (basicsize=120)
```cpp
  +0x10    _base_prio                    obj*   [tp_members]
  +0x18    _canceled_all                 obj*   [tp_members]
  +0x20    arg_list                      obj*   [tp_members]
  +0x28    arg_prio_list                 obj*   [tp_members]
  +0x30    batch_seq                     obj*   [tp_members]
  +0x38    canceled_set                  obj*   [tp_members]
  +0x40    cursor                        obj*   [tp_members]
  +0x48    effective_func_prio           obj*   [tp_members]
```

### _io.TextIOWrapper  (basicsize=200)
```cpp
  +0x28    encoding                      obj   [tp_members]
  +0x20    buffer                        obj   [tp_members]
  +0x58    line_buffering                float   [tp_members]
  +0x59    write_through                 float   [tp_members]
  +0x60    _finalizing                   float   [tp_members]
  +0xb0    __weaklistoffset__            T19   [tp_members]
  +0xb8    __dictoffset__                T19   [tp_members]
```

### DBFindDocArgs  (basicsize=128)
```cpp
  +0x18    db                            obj*   [slot]
  +0x20    db_host                       obj*   [slot]
  +0x30    hint                          obj*   [slot]
  +0x50    read_pref                     obj*   [slot]
  +0x58    seq_key                       obj*   [slot]
  +0x60    seqflag                       obj*   [slot]
  +0x78    unreliable                    obj*   [slot]
```

### Field  (basicsize=112)
```cpp
  +0x18    compare                       obj*   [slot]
  +0x28    default_factory               obj*   [slot]
  +0x38    hash                          obj*   [slot]
  +0x40    init                          obj*   [slot]
  +0x48    kw_only                       obj*   [slot]
  +0x60    repr                          obj*   [slot]
  +0x68    type                          obj*   [slot]
```

### CompetitionAllInfosClient  (basicsize=64)
```cpp
  +0x10    cancel_end_ts                 obj*   [tp_members]
  +0x18    competition_info              obj*   [tp_members]
  +0x20    create_times                  obj*   [tp_members]
  +0x28    invite_village_ts_infos       obj*   [tp_members]
  +0x30    invited_infos                 obj*   [tp_members]
  +0x38    last_end_ts                   obj*   [tp_members]
```

### TimeLimitedCallObject  (basicsize=96)
```cpp
  +0x20    is_canceled                   obj*   [slot]
  +0x28    is_gen                        obj*   [slot]
  +0x30    kwargs                        obj*   [slot]
  +0x38    last_frame_time               obj*   [slot]
  +0x48    schedule_id                   obj*   [slot]
  +0x58    timer_id                      obj*   [slot]
```

### PatchReporter  (basicsize=56)
```cpp
  +0x10    _already_inited               obj*   [tp_members]
  +0x18    _init_failed_flag             obj*   [tp_members]
  +0x20    count_recorder                obj*   [tp_members]
  +0x28    kv_recorder                   obj*   [tp_members]
  +0x30    time_recorder                 obj*   [tp_members]
```

### CorpseModelData  (basicsize=56)
```cpp
  +0x10    cache_time                    obj*   [tp_members]
  +0x18    expire_dist                   obj*   [tp_members]
  +0x20    expire_time                   obj*   [tp_members]
  +0x28    model                         obj*   [tp_members]
  +0x30    position                      obj*   [tp_members]
```

### FrameLimitedManager  (basicsize=64)
```cpp
  +0x10    executing_slot                obj*   [tp_members]
  +0x18    inserting_slot                obj*   [tp_members]
  +0x20    last_call_ts_slots            obj*   [tp_members]
  +0x30    task_count                    obj*   [slot]
  +0x38    task_slots                    obj*   [slot]
```

### TickHelpers  (basicsize=64)
```cpp
  +0x10    _deactived                    obj*   [tp_members]
  +0x18    _tick_interval                obj*   [tp_members]
  +0x20    _tick_timer                   obj*   [tp_members]
  +0x30    entity                        obj*   [slot]
  +0x38    ui_name                       obj*   [slot]
```

### _thread._ExceptHookArgs  (basicsize=32)
```cpp
  +0x20    exc_type                      obj   [tp_members]
  +0x28    exc_value                     obj   [tp_members]
  +0x30    exc_traceback                 obj   [tp_members]
  +0x38    thread                        obj   [tp_members]
```

### BreakableContext  (basicsize=48)
```cpp
  +0x10    breakable_type                obj*   [tp_members]
  +0x18    entity_id                     obj*   [tp_members]
  +0x20    raw_info                      obj*   [tp_members]
  +0x28    space                         obj*   [tp_members]
```

### _io._WindowsConsoleIO  (basicsize=56)
```cpp
  +0x1c    _blksize                      uint   [tp_members]
  +0x18    _finalizing                   float   [tp_members]
  +0x20    __weaklistoffset__            T19   [tp_members]
  +0x28    __dictoffset__                T19   [tp_members]
```

### FileData  (basicsize=104)
```cpp
  +0x10    container                     obj*   [tp_members]
  +0x18    current_index                 obj*   [tp_members]
  +0x20    keep_hashes                   obj*   [tp_members]
  +0x28    last_index                    obj*   [tp_members]
```

### ResourceRefreshRule  (basicsize=512)
```cpp
  +0x1b8   _sampled_collected            obj*   [tp_members]
  +0x1c0   _sampled_collected_total      obj*   [tp_members]
  +0x1c8   allowed_instances             obj*   [tp_members]
  +0x1d0   is_gm_ignore_all_limit        obj*   [tp_members]
```

### CacheQueue  (basicsize=48)
```cpp
  +0x10    free_nodes                    obj*   [tp_members]
  +0x18    other_in_use                  obj*   [tp_members]
  +0x20    player_in_use                 obj*   [tp_members]
  +0x28    sfx_to_node                   obj*   [tp_members]
```

### RefreshData  (basicsize=64)
```cpp
  +0x10    _instance_idc                 obj*   [tp_members]
  +0x20    entity_type                   obj*   [slot]
  +0x28    extra                         obj*   [slot]
  +0x30    instances                     obj*   [slot]
```

### HMAC  (basicsize=56)
```cpp
  +0x10    _hmac                         obj*   [tp_members]
  +0x18    _inner                        obj*   [tp_members]
  +0x20    _outer                        obj*   [tp_members]
  +0x28    block_size                    obj*   [tp_members]
```

### TickController  (basicsize=40)
```cpp
  +0x10    tick_counter                  obj*   [tp_members]
  +0x18    tick_index                    obj*   [tp_members]
  +0x20    tick_interval_factor          obj*   [tp_members]
```

### InviteVillageInfoClient  (basicsize=40)
```cpp
  +0x10    invite_ts                     obj*   [tp_members]
  +0x18    state                         obj*   [tp_members]
  +0x20    village_name                  obj*   [tp_members]
```

### _io.FileIO  (basicsize=56)
```cpp
  +0x18    _finalizing                   float   [tp_members]
  +0x28    __weaklistoffset__            T19   [tp_members]
  +0x30    __dictoffset__                T19   [tp_members]
```

### re.Match  (basicsize=88)
```cpp
  +0x18    string                        obj   [tp_members]
  +0x28    re                            obj   [tp_members]
  +0x30    pos                           T19   [tp_members]
```

### OccupancyHandle  (basicsize=48)
```cpp
  +0x10    expire                        obj*   [tp_members]
  +0x20    released                      obj*   [slot]
  +0x28    zone                          obj*   [slot]
```

### CameraBlend  (basicsize=40)
```cpp
  +0x10    duration                      obj*   [tp_members]
  +0x18    ease_type                     obj*   [tp_members]
```

### CameraPose  (basicsize=48)
```cpp
  +0x10    fov                           obj*   [tp_members]
  +0x0     position                      short   [tp_members]
```

### _Entry  (basicsize=56)
```cpp
  +0x10    cine_controller               obj*   [tp_members]
  +0x18    claimedMoviekeys              obj*   [tp_members]
```

### _io.StringIO  (basicsize=120)
```cpp
  +0x68    __weaklistoffset__            T19   [tp_members]
  +0x60    __dictoffset__                T19   [tp_members]
```

### nt.DirEntry  (basicsize=200)
```cpp
  +0x10    name                          obj*   [tp_members]
  +0x18    path                          obj*   [tp_members]
```

### functools._lru_cache_wrapper  (basicsize=152)
```cpp
  +0x88    __dictoffset__                T19   [tp_members]
  +0x90    __weaklistoffset__            T19   [tp_members]
```

### socket  (basicsize=88)
```cpp
  +0x48    _closed                       obj*   [tp_members]
  +0x50    _io_refs                      obj*   [tp_members]
```

### UUID  (basicsize=32)
```cpp
  +0x10    int                           obj*   [tp_members]
  +0x18    is_safe                       obj*   [tp_members]
```

### ModelData  (basicsize=32)
```cpp
  +0x10    cache_time                    obj*   [tp_members]
  +0x18    model                         obj*   [tp_members]
```

### sqlite3.Connection  (basicsize=216)
```cpp
  +0x88    Warning                       obj   [tp_members]
  +0x90    Error                         obj   [tp_members]
```

### DoublyLinkedList  (basicsize=40)
```cpp
  +0x10    head                          obj*   [tp_members]
  +0x20    tail                          obj*   [slot]
```

### SfxLodVisualTask  (basicsize=48)
```cpp
  +0x20    _need_clear_stale             obj*   [tp_members]
  +0x28    _need_recalc_hide             obj*   [tp_members]
```

### _Line  (basicsize=80)
```cpp
  +0x40    clean                         obj*   [tp_members]
  +0x48    has_comments                  obj*   [tp_members]
```

### NodeInfo  (basicsize=16)
```cpp
  +0x10    enter_trans                   obj*   [tp_members]
  +0x18    exit_trans                    obj*   [tp_members]
```

### LazyModule  (basicsize=32)
```cpp
  +0x10    _real_module                  obj*   [tp_members]
  +0x18    fullname                      obj*   [tp_members]
```

### GenTask  (basicsize=40)
```cpp
  +0x10    _gen                          obj*   [tp_members]
  +0x18    _gen_queue                    obj*   [tp_members]
```

### GenSafeTask  (basicsize=40)
```cpp
  +0x10    _gen                          obj*   [tp_members]
  +0x18    _gen_queue                    obj*   [tp_members]
```

### DampingCalculator  (basicsize=64)
```cpp
  +0x30    curr                          obj*   [tp_members]
  +0x38    update_fov_vel                obj*   [tp_members]
```

### SimpleBitSet  (basicsize=32)
```cpp
  +0x10    _d                            obj*   [tp_members]
  +0x18    _l                            obj*   [tp_members]
```

### _BatchSlice  (basicsize=88)
```cpp
  +0x10    _origin_batch                 obj*   [tp_members]
  +0x18    _origin_index                 obj*   [tp_members]
```

### Channel  (basicsize=32)
```cpp
  +0x10    compress                      obj*   [tp_members]
  +0x18    stream                        obj*   [tp_members]
```

### Slave  (basicsize=32)
```cpp
  +0x10    _conn                         obj*   [tp_members]
  +0x18    namespace                     obj*   [tp_members]
```

### RefCountingColl  (basicsize=32)
```cpp
  +0x10    _dict                         obj*   [tp_members]
  +0x18    _lock                         obj*   [tp_members]
```

### ModuleNamespace  (basicsize=32)
```cpp
  +0x10    _ModuleNamespace__cache       obj*   [tp_members]
  +0x18    _ModuleNamespace__getmodule   obj*   [tp_members]
```

### RefreshInstanceData  (basicsize=56)
```cpp
  +0x20    position                      obj*   [slot]
  +0x30    yaw                           obj*   [slot]
```

### YHHighValueConst  (basicsize=16)
```cpp
  +0x149aa0  registrationProperties        T-125625728   [tp_members]
```

### typing.TypeVar  (basicsize=80)
```cpp
  +0x10    __name__                      obj   [tp_members]
```

### _thread._local  (basicsize=56)
```cpp
  +0x20    __weaklistoffset__            T19   [tp_members]
```

### _lsprof.profiler_entry  (basicsize=32)
```cpp
  +0x20    code                          obj   [tp_members]
```

### _lsprof.profiler_subentry  (basicsize=32)
```cpp
  +0x20    code                          obj   [tp_members]
```

### NVector  (basicsize=24)
```cpp
  +0x10    _data                         obj*   [tp_members]
```

### _struct.Struct  (basicsize=56)
```cpp
  +0x30    __weaklistoffset__            T19   [tp_members]
```

### functools.KeyWrapper  (basicsize=32)
```cpp
  +0x18    obj                           obj   [tp_members]
```

### operator.attrgetter  (basicsize=40)
```cpp
  +0x20    __vectorcalloffset__          T19   [tp_members]
```

### operator.itemgetter  (basicsize=48)
```cpp
  +0x28    __vectorcalloffset__          T19   [tp_members]
```

### operator.methodcaller  (basicsize=64)
```cpp
  +0x38    __vectorcalloffset__          T19   [tp_members]
```

### collections.deque  (basicsize=216)
```cpp
  +0xd0    __weaklistoffset__            T19   [tp_members]
```

### _PreviewBlendInfo  (basicsize=24)
```cpp
  +0x10    _factor                       obj*   [tp_members]
```

### _winapi.Overlapped  (basicsize=152)
```cpp
  +0x28    event                         ulonglong   [tp_members]
```

### IPv4Address  (basicsize=24)
```cpp
  +0x10    _ip                           obj*   [tp_members]
```

### ObjectId  (basicsize=24)
```cpp
  +0x10    _ObjectId__id                 obj*   [tp_members]
```

### ReuseModelData  (basicsize=96)
```cpp
  +0x10    cache_time                    obj*   [tp_members]
```

### VisualTickCache  (basicsize=208)
```cpp
  +0x10    bt_limit_count                obj*   [tp_members]
```

### _HuodongCondExprParser  (basicsize=40)
```cpp
  +0x10    player                        obj*   [tp_members]
```

### PurePayload  (basicsize=24)
```cpp
  +0x10    _fields                       obj*   [tp_members]
```

### TimerProxy  (basicsize=24)
```cpp
  +0x10    timerid                       obj*   [tp_members]
```

### sqlite3.Cursor  (basicsize=104)
```cpp
  +0x10    connection                    obj   [tp_members]
```

### sqlite3.Blob  (basicsize=48)
```cpp
  +0x28    __weaklistoffset__            T19   [tp_members]
```

### EasingCalculator  (basicsize=56)
```cpp
  +0x30    easer                         obj*   [tp_members]
```

### FrameTask  (basicsize=104)
```cpp
  +0x10    arg_prio                      obj*   [tp_members]
```

### WeakValueDict  (basicsize=24)
```cpp
  +0x10    _dict                         obj*   [tp_members]
```

### functools.partial  (basicsize=80)
```cpp
  +0x48    __vectorcalloffset__          T19   [slot]
```

### VisualTask  (basicsize=32)
```cpp
  +0x18    visual_tick_cache             obj*   [slot]
```

### Node  (basicsize=16)
```cpp
  +0x20    prev                          obj*   [slot]
```

### CalculatorBase  (basicsize=48)
```cpp
  +0x28    total_time                    obj*   [slot]
```

## Names for Large Classes (Attributes, Methods, Constants)
### GameWorld (285 attributes)
```
__module__, __firstlineno__, __init__, _exit_after_quality_settled, _dump_and_exit, fix_shader_cache, check_dx11_device_define_macro, check_ios_device_define_macro, delete_old_effect_cache, try_show_engine_too_old_msg, try_show_os_too_old_msg, try_init_post_clear_cache, confirm_run_game, update_os_too_old_lst, try_show_gpu_driver_too_old_msg, on_gpu_driver_update, update_gpu_driver_check_lst, init_pc_bindict, init_region_switch, init_gray_patch_switch, init_multi_language, init_resource_loader, init_network, update_ignore_socket_error, pre_init_bw_battle_registration, init_entity_registration, init_delayed_entity_registration, on_delayed_entity_registration, init_exception_hook, init_global_module, init_cocos_texture_suffix, _snapshot_first_open_after_install, _report_create_role_shader_skip, init_active_ui, _activate_startup_uis, get_shader_compile_stage_timeout, _register_startup_ui_hold_guard, _on_startup_ui_hold_guard, complete_startup_ui_handoff, init_ccs_touch_optimization, update_cocos_proxnode_ui_opt, set_strict_ui_mode, init_profile, init_managers, logic, _wave_logic, post_logic, background_logic, add_post_logic_func, remove_post_logic_func, add_post_post_logic_func, remove_post_post_logic_func, add_pre_logic_func, remove_pre_logic_func, update_average_frame_time, on_frame_rate_change, reset_average_frame, start_profile, add_profile_root_frame, stop_profile, init_extra_debug_features, init_debug_window, print_log_window_help, disable_debug_features, enable_debug_features, get_window_title, update_window_title, _get_texture_suffix, init_editor, init_editor_server, parse_debug_string, refresh_debug_args, get_debug_args, init_replace_path, enable_replace_shader_path, set_replace_path, init_mobile_high_switches, init_settings, init_pc_setting, init_lod_preset, init_program_word_infos, init_renders, enable_weather_engine_flags, enable_metalfx, enable_create_resource_in_loading_thread, enable_check_psk, enable_buffer_fixed, enable_reflection_cubemap_array, enable... (line truncated to 2000 chars)
```
### AppearController (288 attributes)
```
__module__, __firstlineno__, AppearPart, APPEAR_DATA, USE_CHANGE_NEW_MESH, _BXR_LOG_ENABLE, __init__, clear_loop_ref, gender, base_attr_conf, reset_bxr_mtg, start_banxieren, auto_clear_mid, _BXR_TIMELINE_WAIT_CAP, _BXR_TIMELINE_RETRY_INTERVAL, _play_bxr_timeline_when_ready, on_jijia_cache_finish, _get_default_jijia_ids, _precompile_bxr_shader, _precompile_bxr_one, _get_precompile_task_cnt, _get_bxr_warm_state, _is_bxr_warm_all_ready, reset_bxr_warm_state, _is_bxr_pressure_high, _log_bxr_warm_state, add_jijia, _reuse_collided_jijia_submesh, _preadd_jijia_mesh_hidden, _set_jijia_socket_obj_visible, play_socket_anim, _show_preadded_jijia, _is_main_player_ctrl, _appears_has_jijia, _bxr_disable_for_normal_wear, _try_preadd_bxr_jijia, _remove_preadd_bxr_jijia, _rehide_preadded_jijia, _get_default_jijia_base_names, _bxr_enforce_jijia_hidden_if_idle, _BXR_PREADD_GUARD_INTERVAL, _bxr_start_preadd_guard_tick, _bxr_preadd_guard_tick, _force_lod_switch_for_preadd, _force_real_lod_switch_keep, _restore_lod_after_force, _bxr_do_giveup_instant_hide, _instant_hide_fallback, _bxr_restore_global_suppress, _schedule_preadd_bxr_jijia, _on_preadd_bxr_timer, _JIJIA_ANTI_FLASH_DELAY, _hide_jijia_until_ready, _show_jijia_after_ready, _on_jijia_macro_once, _load_jijia_cache_only, _on_jijia_cache_only_loaded, remove_jijia, show_jijia_only, resume_fashion, on_jijia_loaded, set_jijia_submesh_macro, _revert_jijia_macro_for_instant, _apply_screen_door_macro, on_bxr_lod, on_saoguang_loaded, preload_saoguang, _on_saoguang_preloaded, _start_baojia_sfx, set_eff_mat_vis, set_bx_sfx_white_lst, add_bx_white_sfx, _on_banxieren_sfx_loaded, end_banxieren, set_jj_visble, _force_show_jijia_submeshes, _bxr_instant_hide_non_jijia, _bxr_restore_instant_hidden, _bxr_rehide_orig_fashion, ensure_banxieren_mid, _CLEAR_MID_HARD_CAP, _CLEAR_MID_LOAD_AWARE_CAP, _CLEAR_MID_RETRY_INTERVAL, _BXR_OVERLAP_MIN_TICKS, _BXR_OVERLAP_SETTLE_TICKS, _enter_bxr_overlap, _bxr_overlap_hide_ready, _is_jijia_ready, _bxr_armor_shown, ... (line truncated to 2000 chars)
```
### UIManager (230 attributes)
```
__module__, __firstlineno__, __init__, tti_start, tti_phase, tti_end, about_to_hide_mainscreen, inc_about_to_hide_mainscreen, dec_about_to_hide_mainscreen, add_restore_panel, try_restore_panel_before_panel_menu, try_reopen_panel, remove_restore_panel, reload_lru, query_dead_statue, log_kill_msg, on_overflow_lru, on_detect_wait_kill, on_add_kill_ui, add_repeat_timer, cancel_timer, register_event, unregister_event, trigger_event, init_language_patterns, init_layer_nodes, create_fashion_scene, disable_res_cache, restore_res_cache, disable_engine_res_cache, restore_engine_res_cache, try_gc, destroy_fashion_scene, destroy_use_fashion_scene_panel, init_ui_keys, init_mouse, memory_panel_statistics_dict_check, memory_panel_info_send, on_ui_key_down, reinit_design_resolution, do_reinit_design_resolution, update_window_size, init_design_resolution, font_scale_condition_match, set_global_font_scale_and_refresh_max, get_dest_panel_name, get_destroy_panel_name, get_source_panel_name, open_panel, create_magic_panels, remove_magic_panels, is_exist, is_active, is_loaded, is_active_and_loaded, destroy_if_exists, detect_panel_class_from_module, __getattr__, add_to_scene, remove_from_scene, request_clear_ui_cache, clear_ui_cache, clear_director_cache, clear_all_cache, init_default_ui, post_init_default_ui, is_default_ui, load_default_uis, unload_all_ui, reload_panel_when_switch_pc_mode, play_btn_click_sound, load_async_image_data, load_font_data, hide_react_ui, reset_react_ui, _reset_react, popup, show_all_ui, hide_all_ui, _update_panels_visible, is_panel_visible, add_visible_conf, remove_visible_conf, enable_visible_conf, is_main_screen_panels_visible, recover_main_screen_panels_visible, set_main_screen_panels_visible, get_main_screen_panels, try_recover_pms_auto, _need_auto_recover, _do_recover_pms_auto, _try_recover_panel_menu_residual, framing_close_non_default_uis, close_non_default_uis, do_close_non_default_uis, is_menu_panel_active, open_menu_pre_check, open_menu_panel, show_ne... (line truncated to 2000 chars)
```
### PlayerAppearController (150 attributes)
```
__module__, __firstlineno__, AppearPart, APPEAR_DATA, CONTACT_SHADOW_PP_NAME, USE_CHANGE_NEW_MESH, last_appear_id_by_part, DEBUG_LINK_DIR_REPLACES, __init__, get_do_face, is_g_player, get_face_entity_id, is_same_model_as_info, _is_same_zx_part_model, get_use_change_new_mesh, enable_change_same_mesh, get_race, reset_face, set_face_use_high_hair_model, dynamic_socket_state, set_socket_keep_state, show_dynamic_socket_anim_once, get_dynamic_socket_names, get_dynamic_macro_name, update_socket_visible, get_body_sub_models, hide_dynamic_socket_models, try_show_socket_objs, show_dynamic_socket_models, try_socket_anim_macro, set_model_macro, update_do_face, _destroy_face_and_hair_model, get_root_path, set_appear_info_app_id, init_wpk_mode_vars, release_wpk_mode_vars, _is_wpk_fallback_active, _check_uncap, get_wpk_mode_fallback_appear_id, on_wpk_download_state_callback, _schedule_wpk_fallback_load_model, load_model, _on_root_loaded, on_lod_switched, set_module_appears, set_module_appear, unset_module_appear, render_cybrog_skin, end_banxieren, update_cybrog_skin_render, can_enable_soft_bone, check_extra_bag_when_mesh_loaded_and_diff_model, _on_mesh_loaded, on_model_scale_changed, get_socket_model_dict, enable_eyes_look_at_anim_graph, set_anim_graph_look_at, enable_leg_ik, set_soc_hand_ik_graph, _refresh_soft_bones, check_and_set_root_model_soft_bone_v2, set_soft_bones_enabled, update_pbd_soft_bone, update_soft_bone, set_appears, set_appears_detail, on_appears_detail_changed, _set_appears_detail, set_appears_info_batch, _is_timeline_state_only_change, on_appears_detail_part_changed, update_appears_detail_color, update_appears_detail_color_all_part, set_part_visible, get_appears_changed_by_do_face, get_module_appears_changed, change_appear, try_change_race_by_change_appear, update_face_model_visible, on_hair_changed, rest_hair_macro, _resolve_part_load_path, _load_part, model_fengdi_loaded, model_fengdi_loading, now_fengdi_path, get_fengdi_path, try_load_green_fengdi, try_remove... (line truncated to 2000 chars)
```
### WeaponControllerBase (133 attributes)
```
__module__, __firstlineno__, INVOKE_QUALIFIED_BY_CLS, CAPTURE_PREVIEW_ANIM, IS_DELEGATED, PrepareState, ChargeState, FireState, FreeState, ReloadState, SwitchState, PreviewState, SightState, ShieldState, SkillState, ArtifactState, StateClassDict, __init__, _invalidate_state_cls_cache, try_update_equip_data, is_in_fire_cd, get_next_fire_delay, _init_all_states, on_init, init, space, on_space_ready, on_space_gone, wpc_on_add_buff, wpc_on_remove_buff, on_hold_event, check_fire_event, play_capture_preview_attack, _need_hide_weapon_for_capture_preview, _hide_weapon_for_capture_preview, play_capture_studio_preview, _play_knife_light_sfx_on_pph, _play_knife_light_sfx_on_owner, _async_attach_knife_light_sfx, _do_attach_knife_light_sfx, stop_capture_studio_preview, on_fire_event, on_show_res_shader_event, on_reborn_collect_event, on_fire_pause_event, is_bullet_model_visible, set_bullet_model_visible, can_enter_fire_state, use_nucleus_special_reload, reload_start, reload_end, reload_event, switch_start, get_switch_aim_scale, switch_end, play_animation, charge_hurt_percent, charge_percents, on_state_cancel, on_destroy, destroy, calc_bullet_hurt_percent, calc_explode_hurt_percent, calc_explode_hurt_percent_new, after_hurt_calc, after_hurt_calc_with_entity, _try_add_buff, check_calc_fire_args_affect, check_calc_fire_blast_args_affect, ignore_atk_check, get_blast_damage_info, do_calc_blast_fire, calc_blast_fire, do_calc_fire_args, check_server_hit_opt_miss, trans_server_hit_body_part, get_left_pistol_rate, need_delay_explode, try_add_delay_explode, notify_invalid_attacked, on_hurt_calc_finish, trigger_weapon_controller_calc_event, explode_hurt_calc, on_explode_with_candidates, on_explode_without_candidates, update_hurt_calc_additional_data, do_fire_monster, add_stright_bullet, get_straight_bullet_type, calc_fire_args, calc_fire_args_when_do_fire_multi, need_fix_charge_server_charge_percent, _calc_fire_args_internal, check_effect_bullet_fire_info, get_rogue_knight_snapshot, ensure... (line truncated to 2000 chars)
```
### TaskSharedData (15 attributes)
```
__module__, __firstlineno__, __slots__, __init__, init_and_clear, __static_attributes__, all_players_dict, bt_entities, enemy_drone_monsters, float_buildings, float_monsters, friend_drone_monsters, other_monsters, pet_monsters, __doc__
```
### DistAoiInfo (25 attributes)
```
__module__, __firstlineno__, __slots__, __init__, __str__, __repr__, __lt__, __static_attributes__, check_entity_owner_is_player, daoi, eid, entity, entity_type, in_aoi_dist, in_aoi_ts, is_enemy_camp, is_force_aoi, last_entity_camp, last_player_camp, not_pick_other_drone, out_aoi_ts, pick_by_simple, pick_trans_mode, quality_vis, __doc__
```
## https://github.com/duk142857?tab=repositories
