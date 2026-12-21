Build a complete, playable third-person 3D arcade flight combat game called “Sky Raiders — Metal Storm HD” in Three.js. Deliver a single self-contained index.html with an English interface. Embed the engine, CSS, JavaScript, shaders, artwork, fonts and required license notices. It must run directly from disk with the network disabled and also work as a static site on Vercel.

THE FIRST DOGFIGHT

Open on a sunlit harbor. A grinning green orc pilot in brass goggles leans over the controls of a red, scrap-built fighter. Its propeller spins in front of a painted shark mouth. An armored airship drifts past the sun. Let the player test the twin guns right here, then hit TAKE OFF.

After a short countdown, settle the chase camera just behind the wings. A Hunter banks across the reticle as a second plane dives in from the right. Let the player roll under its tracers, boost between two floating gun platforms and fire a burst that tears the Hunter’s wing away. Switch to the Tesla Cannon. A bright blue arc leaps from a bomber to its escort. The radar shows fresh contacts behind the player. Make this sequence possible through normal flight, enemy decisions, weapon effects and collisions.

ART DIRECTION

Aim for a hand-inked dieselpunk adventure comic in motion. Use original low-poly 3D models with chunky silhouettes, dark outlines, sharp bands of light and shadow, chipped paint, rivets, welded seams and restrained halftone texture. Give the orc aviators expressive eyes, protruding tusks, leather straps, oversized goggles and improvised armor. Show the pilot, moving propellers, barrels, exhausts and control surfaces from the chase camera.

Set the action over Brass Bay. Layer a reflective turquoise sea, distant hazy mountains, enormous warm clouds, cranes, cables, radar dishes, smokestacks and floating industrial islands with glowing thrusters. Use depth haze and moving reflections to convey speed and altitude. Let the sky shift between day, sunset, thunderstorm and night. Add rain, lightning and beacon lights. Preserve silhouettes and readable targets in every condition. Allow a manual sky override.

Use deep ink #201A25, worn ivory #FFF1D1, golden yellow #FFBF20, hot red #EF3618 and cool turquoise accents. On the title screen, place a large distressed, italic SKY RAIDERS wing emblem on the left and an animated close-up of the selected aircraft on the right. Put TAKE OFF and MISSIONS below the emblem. Place aircraft and weapon selectors below the plane. Offer Gun Range, weather, sound and fullscreen controls along the top. Use bold condensed lettering, skewed panels, heavy outlines and short labels. Keep the center of the flight view clear.

FLIGHT AND CONTROLS

Give each plane continuous forward motion, smooth pitch and bank, inertia, gentle auto-leveling and a damped chase camera. Ease into turns and out of them. Give the mouse a small center dead zone and a progressive response toward the screen edges. Keep fine corrections steady. Clear held inputs on pause, focus loss and menu transitions. A menu click must never send the plane into a dive.

Make the whole game playable with a mouse alone. Steer by moving relative to screen center. Hold left click for guns, right click for the selected special, scroll to switch weapons, tap the middle button to roll and hold it to boost. Provide a clickable PURSUE control with a visible cooldown.

Support WASD or arrows for steering, Space for guns, X for special fire, C or 1–4 to select weapons, Q/E for rolls, Shift for boost, F for pursuit and Escape for pause. Include a virtual flight stick and large touch controls for mobile. Support fast switching between input devices.

AIRCRAFT AND WEAPONS

Give the three aircraft visibly different frames, handling, recoil and engine sounds.

• Red Jackal — red all-round fighter with 110 armor and twin heavy machine guns.
• Yellowjacket — agile yellow interceptor with 84 armor and a fast six-barrel Gatling gun.
• Iron Tusk — slower teal gunship with 152 armor and hard-hitting twin cannons.

All four special weapons are available at takeoff. Give each its own reload timer. Rocket Swarm launches six guided rockets. Tesla Cannon chains a stun between targets. Flamethrower projects a short, wide cone that leaves enemies burning. Magnetic Harpoon latches onto a target and reels it closer. Show the physical effect, useful range and readiness of each weapon. Reward well-timed bursts with accurate fire and a combo multiplier up to ×5. Sustained gunfire builds heat.

After the first sector, offer Heavy Bore for harder hits, Belt Drive for rapid fire or Scattergun for a wider spread. After the second, offer Arc Rounds for chain lightning, Blast Caps for an explosive fourth volley or Frost Core for longer bursts. Make all nine combinations playable. Give the Gun Range a live Test Fire button so the player can hear and see the differences before committing.

FOUR MISSIONS

1. METAL STORM — Clear three patrol waves with 9, 12 or 15 enemy planes in total depending on difficulty. Destroy three flak batteries. Take out all four engines on the armored airship Dreadjaw to expose its reactor. Finish with a staged airship breakup and falling wreckage.

2. GATE CRASH — Race through 12 golden gates in three sectors. Each gate adds time. Reward precise center crossings, preview the next gate and place interceptors along the route. Let a skilled player save seconds with a clean racing line and well-timed boost.

3. SKY FREIGHT — Protect a moving blue freighter for three 20-second legs. Mark incoming bombers with red diamonds. Launch coordinated attacks from different directions. Track cargo hull separately and end the mission if the freighter is destroyed.

4. BLACK ACES — Hunt Red Fang, Iron Maw and Volt Viper in sequence. Show glowing links to shield escorts. Destroy the linked escorts to expose the leader. Add independent defenders and reserve escorts as the hunt escalates.

OPPOSITION AND DESTRUCTION

Give Hunters, Bombers, Rammers and Aces distinct tactics. Hunters pursue and flank. Bombers commit to attack runs. Rammers telegraph a charge. Aces evade, use flares and re-engage from a new angle. Coordinate attack slots so some enemies pressure the player while others climb, circle or cover a damaged ally. Make pilots avoid terrain and break off dangerous approaches. Cap simultaneous hostile aircraft at 5, 7 or 9 by difficulty. Show the wave number and remaining threats.

Model hits on wings, tail, engines and fuselage. Use projectile paths and impact speed to distinguish a grazing hit from a fatal collision. Aircraft can break apart from gunfire, crashes into structures, midair collisions or impacts with the sea. Detach actual model parts with inherited velocity, spin and gravity. Add sparks, fuel fires, smoke trails, water splashes and explosive fuel tanks. Keep hit flashes, comic impact words and camera shake brief enough to preserve aim.

HUD AND PROGRESSION

Put armor and reserves at upper left, the current objective and progress at upper center, score at upper right, speed, boost, heat and weapon cooldowns at lower left, and radar at lower right. Show a central reticle, target name, range, directional threat indicators and clear warnings. Make the next action obvious during every objective change.

Offer Rookie, Raider and Ace. Rookie has three aircraft and continuous pursuit assistance. Raider has three aircraft, four seconds of pursuit and three seconds of recovery. Ace has two aircraft, 2.5 seconds of pursuit and four seconds of recovery. Increase enemy pressure as difficulty rises. Keep pursuit optional.

Award up to three stars per mission and difficulty for 36 total. Award victory, a clear without losing an aircraft and a mission-specific challenge. Use par times of 95 seconds for Metal Storm, 45 for Gate Crash and 66 for Black Aces. Require at least 70% cargo hull for Sky Freight. Unlock Turbo, Gyro and Rack at 2, 5 and 9 stars for faster boost recovery, quicker rolls and faster special reloads. Save records, medals, fastest times, best scores and selected settings in localStorage. Provide retry, mission selection and return to hangar after each run.

SOUND

Use Web Audio to make the primary guns feel heavy and mechanical. Layer a short low-frequency pressure hit, a sharp muzzle crack, a metallic bolt return, scattered casing ticks and a decaying outdoor echo. Alternate stereo positions for wing guns. Vary six takes per aircraft and match every shot to a real muzzle flash. Give the Gatling a spinning motor and the cannons a slower, deeper report. Let the final shot ring out when the trigger is released.

Blend propeller, wind and engine pitch with speed, load and boost. Lower the engine slightly under gunfire. Give rockets, electricity, fire, the harpoon, ricochets, nearby flybys and structural breaks distinct spatial cues. Unlock sound on the first user gesture, limit peaks and provide mute.

DELIVERY AND TESTS

Use requestAnimationFrame with simulation substeps no longer than 1/90 second. Reuse geometry, pool projectiles and debris, instance repeated effects and adapt rendering resolution to frame rate. Respect reduced-motion preferences. Keep the HUD legible in landscape and portrait.

Deliver the finished HTML. Test every mission on all three difficulties, every aircraft, all four special weapons, all nine gun combinations, victory and defeat, mouse-only flight, keyboard control, touch input, pause, restart and saved progress after reload. Check the offline file and a clean browser session. Report what you tested and any remaining limitations.
