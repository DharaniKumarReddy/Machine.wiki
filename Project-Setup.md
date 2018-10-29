git clone https://github.com/DharaniKumarReddy/Machine.git
cd onlife-ios
sudo gem install cocoapods   # Or `bundle install` for fuller set up, such as for CI tasks
pod setup                    # Only required once
pod install                  # This needs to be re-run whenever the Podfile changes
open Franziskaner Munchen.xcworkspace