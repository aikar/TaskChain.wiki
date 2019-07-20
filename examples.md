 public void performRun() {
	        	THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.newChain().async(new TaskChainTasks.GenericTask() {
					@Override
					public void runGeneric() {
						/*------------------------SETTINGS---------------------*/
			    		Settings LOAD_CARD_SUCCESS = Settings.LOAD_CARD_SUCCESS;
			    		Settings LOAD_CARD_FAIL = Settings.LOAD_CARD_FAIL;
			    		/*-----------------------------------------------------*/
			    		
	    				String id = THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
			    				.ChoDuyetFileConfiguration()
			    				.getString("Cho-Duyet-File." + uuid + ".TransactionId");
	    				
	    				String status = CONNECT_API.CONNECT_API$1.CONNECT_API$2.SLOW_CARD.CARD_STATUS(id);
	    	    		
	    	    		Date date = new Date();
	        			SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");
	        			sdf.setTimeZone(TimeZone.getTimeZone("Asia/Ho_Chi_Minh"));
	        			sdf.format(date);
	        			
	        			int year = date.getYear() + 1900;
	        			int month = date.getMonth() + 1;
	    				
	        			String time = date.getDate() + "/" + month + "/" + year + " "
	        					+ date.getHours() + ":" + date.getMinutes() + ":" + date.getSeconds();
		    		
	        			switch (status) {
	        				case "-10":
	        					CmdsInterface.CmdsInterface$1.CmdsInterface$2.CmdsAPI.sender(player).sendPath(LOAD_CARD_FAIL.getPath());
	        					
	        					THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Player",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Player"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".TransactionId",
										id);
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Type",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Type"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Serial",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Serial"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Pin",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Pin"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Value",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getInt("Cho-Duyet-File." + uuid + ".Value"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFileConfiguration()
								.set("The-Sai-Logs." + uuid + ".Time",
										time);
								
								try {
									THE_SIEU_TOC
									.THE_SIEU_TOC$1
									.THE_SIEU_TOC$2
									.TheSaiFileConfiguration()
									.save(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheSaiFile());
								} catch (IOException ex) {
									ex.printStackTrace();
								}
																
								if (THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.isEnable()) {
									THE_SIEU_TOC$2.MYSQL().add(id, 
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Player"),
											
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Type"),
											
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Serial"),
											
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Pin"),
											
											String.valueOf(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getInt("Cho-Duyet-File." + uuid + ".Value")), 2);
								}
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFileConfiguration().set("Cho-Duyet-File." + uuid, null);
	        					
								try {
									THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFileConfiguration().save(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFile());
								} catch (IOException e) {
									e.printStackTrace();
								}
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.AsyncManager().removeInTask(uuid);
								
	        					break;
	        				case "00":
	        					CmdsInterface.CmdsInterface$1.CmdsInterface$2.CmdsAPI.sender(player).sendPath(LOAD_CARD_SUCCESS.getPath());
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Player",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Player"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".TransactionId",
										id);
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Type",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Type"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Serial",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Serial"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Pin",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getString("Cho-Duyet-File." + uuid + ".Pin"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Value",
										THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getInt("Cho-Duyet-File." + uuid + ".Value"));
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFileConfiguration()
								.set("The-Dung-Logs." + uuid + ".Time",
										time);
								
								if (THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TopFileConfiguration().get("File-Save-Data." + CmdsAPI.sender(player).toPlayer().getName()) != null) {
									THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TopFileConfiguration()
									.set("File-Save-Data." + CmdsAPI.sender(player).toPlayer().getName(), 
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getInt("Cho-Duyet-File." + uuid + ".Value"));
								} else {
									THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TopFileConfiguration()
									.set("File-Save-Data." + CmdsAPI.sender(player).toPlayer().getName(),
											
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TopFileConfiguration()
											.getLong("File-Save-Data." + CmdsAPI.sender(player).toPlayer().getName())
											+
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getInt("Cho-Duyet-File." + uuid + ".Value"));
								}
								
								try {
									THE_SIEU_TOC
									.THE_SIEU_TOC$1
									.THE_SIEU_TOC$2
									.TopFileConfiguration()
									.save(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TopFile());
								} catch (IOException ex) {
									ex.printStackTrace();
								}
								
								try {
									THE_SIEU_TOC
									.THE_SIEU_TOC$1
									.THE_SIEU_TOC$2
									.TheDungFileConfiguration()
									.save(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.TheDungFile());
								} catch (IOException ex) {
									ex.printStackTrace();
								}
								
								int value = THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
										.ChoDuyetFileConfiguration()
										.getInt("Cho-Duyet-File." + uuid + ".Value") / 1000;

				    			int valueOf = THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.THE_SIEU_TOC_CLASS()
				    					.getConfig().getInt("Prize." + value);
				    			String str = THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.THE_SIEU_TOC_CLASS()
				    					.getConfig().getString("Bonus");
				    			int bonus = Integer.valueOf(str.substring(0, str.indexOf("%")));
				    			int total = valueOf + ((valueOf * bonus) / 100);
				    			
				    			for (String _string : THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.THE_SIEU_TOC_CLASS().getConfig().getStringList("Rewards." + value + ".Commands")) {
				    				
				    				String _datum = _string.substring(0, _string.indexOf(":"));
				    				String _command = _string.substring(_string.indexOf(":")).replaceFirst("(: |\\:)", "");
				    				
				    				switch(_datum.toUpperCase()) {
				    					case "CONSOLE":
				    						performCommand(Sender(), _command
				    								.replaceAll("(\\{player}|\\{donater})", player.getName())
				    								.replaceAll("(\\{price})", String.valueOf(total)));
				    						break;
				    					case "OP":
				    						if (player != null) {
				    							if (player.isOp()) {
				    								performCommand(player, _command
				    										.replaceAll("(\\{player}|\\{donater})", player.getName())
				    	    								.replaceAll("(\\{price})", String.valueOf(total)));
				    							} else {
				    								try {
				    									player.setOp(true);
				    									performCommand(player, _command
				    											.replaceAll("(\\{player}|\\{donater})", player.getName())
				    		    								.replaceAll("(\\{price})", String.valueOf(total)));
				    								} catch (Exception ex) {
				    									ex.printStackTrace();
				    								} finally {
				    									player.setOp(false);
				    								}
				    							}
				    						}
				    						break;
				    					case "MESSAGE":
				    						if (player != null) {
				    							performMessage(player, _command
				    									.replaceAll("(\\{player}|\\{donater})", player.getName())
					    								.replaceAll("(\\{price})", String.valueOf(total)));
				    						}
				    						break;
				    					default:
				    						break;
				    				}
				    			}
								
								if (THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.isEnable()) {
									THE_SIEU_TOC$2.MYSQL().add(id, 
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Player"),
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Type"),
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Serial"),
											THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getString("Cho-Duyet-File." + uuid + ".Pin"),
											String.valueOf(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2
											.ChoDuyetFileConfiguration()
											.getInt("Cho-Duyet-File." + uuid + ".Value")), 1);
								}
								
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFileConfiguration().set("Cho-Duyet-File." + uuid, null);
	        					
								try {
									THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFileConfiguration().save(THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.ChoDuyetFile());
								} catch (IOException e) {
									e.printStackTrace();
								}
	        					
								THE_SIEU_TOC.THE_SIEU_TOC$1.THE_SIEU_TOC$2.AsyncManager().removeInTask(uuid);
								
	        					break;
	        				default:
	        					break;
	        			}
	    			}
			    }).execute();
			}