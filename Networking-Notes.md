There are five programs that communicate over the network to make data collection happen in SLTK; each could potentially be at a different IP address.

![sltk network topography](https://raw.githubusercontent.com/jhdewitt/sltk/master/img/sltk_network_topo.png)

## Editing Network Configuration
There are two places to change network addresses/ports:
* `ports.h`
* `slcapture.py` (top of file)

## Ports

1. `slcapture.py` (main program)
   * **IN**:
     * `8080` : images from `mjpg-streamer`
     * `4010` : scan parameter and trigger from `slcontrol` 
     * `4010` : status updates from `sldisp`
     * `4040` : status updates from `slturn`
   * **OUT**:
     * `4011` : progress update to `slcontrol`
     * `4021` : pattern requests to `sldisp`
     * `4041` : rotation requests to `slturn`

2. `mjpg-streamer` (camera)
   * **OUT**:
     * `8080` : JPG images to `slcapture`
3. `sldisp` (projector)
   * **IN**:
     * `4021` : pattern requests from `slcapture`, `slcontrol`
   * **OUT**:
     * `4010` : status updates to `slcapture`

4. `slcontrol` (GUI)
   * **IN**:
     * `4011` : progress update from `slcapture`
   * **OUT**:
     * `4010` : scan parameters and trigger to `slcapture`
     * `4021` : pattern requests to `sldisp`

5. `slturn` (turntable)
   * **IN**:
     * `4041` : rotation requests from `slcapture`
   * **OUT**:
     * `4040` : progress update to `slcapture`