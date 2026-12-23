<template>
  <b-container class="p-0">
    <template v-if="canManageMemberships">
      <div>
        <h5>View Members</h5>
        <b-form inline @submit="onSubmit" @reset="onReset">
          <b-input-group
            id="input-group-first-name"
            class="col-md-2 col-sm-12 p-1"
            label="First name contains"
            label-for="input-first-name"
            label-sr-only
          >
            <b-form-input id="input-first-name" v-model="queryParams.first_name" placeholder="First name contains"></b-form-input>
          </b-input-group>
          <b-input-group
            id="input-group-last-name"
            class="col-md-2 col-sm-12 p-1"
            label="Last name contains"
            label-for="input-last-name"
            label-sr-only
          >
            <b-form-input id="input-last-name" v-model="queryParams.last_name" placeholder="Last name contains"></b-form-input>
          </b-input-group>
          <b-input-group id="input-group-username" class="col-md-2 col-sm-12 p-1" label="Username contains" label-for="input-username" label-sr-only>
            <b-form-input id="input-username" v-model="queryParams.username" placeholder="Username contains"></b-form-input>
          </b-input-group>
          <b-input-group id="input-group-email" class="col-md-2 col-sm-12 p-1" label="Email contains" label-for="input-email" label-sr-only>
            <b-form-input id="input-email" v-model="queryParams.email" placeholder="Email contains"></b-form-input>
          </b-input-group>
          <b-input-group class="col-md-2 col-sm-12 p-1">
            <b-button type="submit" variant="outline-primary" :disabled="isBusy" block>
              <span>Filter</span>
            </b-button>
          </b-input-group>
          <b-input-group class="col-md-2 col-sm-12 p-1">
            <b-button type="reset" variant="outline-warning" :disabled="isBusy" block>
              <span>Reset</span>
            </b-button>
          </b-input-group>
        </b-form>
        <b-table id="members-table" :items="data.results" :fields="fields" responsive :busy="isBusy" show-empty>
          <template v-slot:table-busy>
            <br />
            <div class="text-center my-2"><i class="fa fa-spin fa-spinner" /> Loading members...</div>
            <br />
          </template>
          <template v-slot:empty>
            <div>
              <center>
                <div>No members found</div>
                <br />
              </center>
            </div>
          </template>
          <template v-slot:cell(remove_member)="data">
            <b-link
              v-if="data.item.role !== 'PI' || canRemovePrincipalInvestigators"
              href="#"
              :disabled="deleteMembership.isBusy"
              @click="confirm(getMembershipDeleteConfirmationMessage(data.item.email), removeMember, { membership: data.item })"
            >
              <span class="text-danger mx-auto"><i class="far fa-trash-alt"></i></span>
            </b-link>
          </template>
          <template v-slot:cell(simple_interface)="data">
            <i v-if="data.item.simple_interface" class="fa fa-check"></i>
          </template>
          <template v-slot:cell(email)="data">
            <a :href="'mailto:' + data.item.email">{{ data.item.email }}</a>
          </template>
          <template v-slot:cell(time_limit)="data">
            <span v-if="data.item.time_limit < 0">No Limit</span>
            <span v-else>{{ (data.item.time_limit / 3600) | formatFloat(3) }}</span>
            <!-- Principal investigators cannot have a time limit -->
            <template v-if="data.item.role !== 'PI'">
              <b-link v-b-toggle="'collapse-' + data.item.username" href="#"><i class="fas fa-edit ml-1"></i></b-link>
              <b-collapse :id="'collapse-' + data.item.username">
                <b-form>
                  <b-form-group>
                    <b-form-input
                      :id="'dropdown-form-user-limit-' + data.item.username"
                      v-model="limit.timeLimitByMembershipId[data.item.id]"
                      type="number"
                      size="sm"
                      min="0"
                      step="0.01"
                      placeholder="Hours"
                    ></b-form-input>
                  </b-form-group>
                  <b-button variant="outline-primary" size="sm" block :disabled="limit.isBusy" @click="setUserLimit(data.item.id)">
                    Set Limit
                  </b-button>
                  <b-button variant="outline-warning" size="sm" block :disabled="limit.isBusy" @click="resetUserLimit(data.item.id)">
                    Remove Limit
                  </b-button>
                </b-form>
              </b-collapse>
            </template>
          </template>
          <template v-slot:cell(time_used_by_user)="data">
            {{ (data.item.time_used_by_user / 3600) | formatFloat(3) }}
          </template>
        </b-table>
        <ocs-pagination
          v-if="!isBusy"
          table-id="members-table"
          :per-page="queryParams.limit"
          :total-rows="data.count"
          :current-page="currentPage"
          @pageChange="onPageChange"
        ></ocs-pagination>
        <br />
      </div>
    </template>
  </b-container>
</template>
<script>
import _ from 'lodash';
import $ from 'jquery';
import { OCSMixin, OCSUtil } from 'ocs-component-lib';

import { clearAndSetErrorsMixin } from '@/components/util/utilMixins.js';

export default {
  name: 'MembersTable',
  filters: {
    formatFloat: function(value, precision) {
      return OCSUtil.formatFloat(value, precision);
    }
  },
  mixins: [OCSMixin.paginationAndFilteringMixin, OCSMixin.confirmMixin, clearAndSetErrorsMixin],
  props: {
    proposalId: {
      type: String,
      required: true
    },
    proposalIsPublic: {
      type: Boolean,
      required: true
    },
    canManageMemberships: {
      type: Boolean,
      required: true
    },
    canRemovePrincipalInvestigators: {
      type: Boolean,
      default: false
    }
  },
  data: function() {
    let simpleInterfaceClass = this.proposalIsPublic ? '' : 'd-none';
    let fields = [
      {
        key: 'first_name'
      },
      {
        key: 'last_name'
      },
      {
        key: 'username',
        label: 'Username'
      },
      {
        key: 'email'
      },
      {
        key: 'role'
      },
      {
        key: 'time_limit',
        label: 'Hour Limit'
      },
      {
        key: 'time_used_by_user',
        label: 'Hours Requested'
      },
      {
        key: 'simple_interface',
        tdClass: simpleInterfaceClass,
        thClass: simpleInterfaceClass
      },
      {
        key: 'remove_member',
        label: 'Remove'
      }
    ];
    return {
      deleteMembership: {
        isBusy: false
      },
      limit: {
        timeLimitByMembershipId: {}, // Keys are membership IDs, values are time limit
        isBusy: false
      },
      fields: fields
    };
  },
  computed: {
    observationPortalApiUrl: function() {
      return this.$store.state.urls.observationPortalApi;
    }
  },
  watch: {
    data: function(newMembers) {
      for (let member of newMembers.results) {
        if (member.time_limit >= 0) {
          this.limit.timeLimitByMembershipId[member.id] = member.time_limit / 3600;
        } else {
          this.limit.timeLimitByMembershipId[member.id] = null;
        }
      }
    }
  },
  methods: {
    initializeDataEndpoint: function() {
      // PIs first, then CoIs, each alphabetical by username. The role is descending because 'PI' sorts after 'CI'.
      return this.$store.state.urls.observationPortalApi + '/api/memberships/?ordering=-role,user__username';
    },
    initializeDefaultQueryParams: function() {
      const defaultQueryParams = {
        proposal: this.proposalId,
        first_name: '',
        last_name: '',
        username: '',
        email: '',
        limit: 25,
        offset: 0
      };
      return defaultQueryParams;
    },
    onSuccessfulDataRetrieval: function() {
      this.clearErrors();
    },
    onErrorRetrievingData: function(response) {
      this.setErrorsOnFailedAJAXCall(response);
    },
    addMessage: function(text, variant) {
      this.$store.commit('addMessage', { text: text, variant: variant, namespace: 'members-table' });
    },
    clearMessages: function() {
      this.$store.commit('clearNamespacedMessages', 'members-table');
    },
    getMembershipDeleteConfirmationMessage: function(email) {
      return 'Are you sure you want to remove ' + email + ' from this proposal?';
    },
    removeMember: function(args) {
      this.clearMessages();
      this.deleteMembership.isBusy = true;
      let that = this;
      $.ajax({
        method: 'DELETE',
        url: this.observationPortalApiUrl + '/api/memberships/' + args.membership.id + '/'
      })
        .done(function() {
          that.addMessage('Membership deleted', 'success');
          that.update();
          that.$emit('membershipRemoved', args.membership);
        })
        .fail(function(response) {
          if (response.status === 404) {
            that.addMessage(
              'The membership that you tried to delete does not exist, please try refreshing your page to get an updated list',
              'danger'
            );
          } else if (response.status === 400) {
            // Raised when removing the only principal investigator of the proposal
            that.addMessage(_.join(response.responseJSON, ' '), 'danger');
          } else {
            that.addMessage('There was a problem deleting the membership, please try again', 'danger');
          }
        })
        .always(function() {
          that.deleteMembership.isBusy = false;
        });
    },
    setMembershipLimit: function(timeLimitHours, membershipId) {
      this.clearMessages();
      this.limit.isBusy = true;
      let that = this;
      $.ajax({
        method: 'POST',
        url: this.observationPortalApiUrl + '/api/memberships/' + membershipId + '/limit/',
        data: { time_limit_hours: timeLimitHours }
      })
        .done(function(response) {
          that.addMessage(response.message, 'success');
          that.update();
        })
        .fail(function(response) {
          if (response.status === 400) {
            that.addMessage('Please enter a valid limit', 'danger');
          } else if (response.status === 403) {
            // This should never actually happen given that only users who can manage memberships are shown the forms to update the limits
            that.addMessage('You do not have permission to update limits', 'danger');
          } else {
            that.addMessage('There was a problem updating the limit, please try again', 'danger');
          }
        })
        .always(function() {
          that.limit.isBusy = false;
        });
    },
    setUserLimit: function(membershipId) {
      this.setMembershipLimit(this.limit.timeLimitByMembershipId[membershipId], membershipId);
    },
    resetUserLimit: function(membershipId) {
      // A negative number means no limit
      this.setMembershipLimit(-1, membershipId);
    },
    fieldAlreadyExists: function(key) {
      let fieldAlreadyExists = false;
      for (let field of this.fields) {
        if (field.key === key) {
          fieldAlreadyExists = true;
          break;
        }
      }
      return fieldAlreadyExists;
    }
  }
};
</script>
