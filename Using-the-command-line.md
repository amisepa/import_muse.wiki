# Launch eeglab

`eeglab`

# Importing options

`EEG = import_muse;                                                       %Input everything with GUI`

`EEG = import_muse(file_path);                                            %Input filepath and select options with GUI)`

`EEG = import_muse(file_path, 1);                                         %Import EEG only`

`EEG = import_muse(file_path, 1, 1, 1, 0, 1, 1);                          %Import everything and export with EEG (Muse Monitor)`

`EEG = import_muse(file_path, 1, 1, 1, 1, 0, 1);                          %Import everything and export with EEG (Muse Direct)`

`[EEG, ACC, GYR, PPG, AUX] = import_muse(file_path, 1, 1, 1, 0, 1, 2);    %Import everything as separate outputs (Muse Monitor)`

`[EEG, ACC, GYR, PPG, AUX] = import_muse(file_path, 1, 1, 1, 1, 0, 2);    %Import everything as separate outputs (Muse Direct)`